# Kubernetes RBAC — Observability Tool Access Control

A production-aligned implementation of Role-Based Access Control (RBAC) in Kubernetes, scoped to a dedicated observability namespace. This project goes beyond configuration — it validates enforcement through a live deployment, simulates real misconfiguration scenarios, and demonstrates how authorization failures behave at the API server level.

---

## What This Project Is

Most RBAC tutorials stop at applying manifests and running `kubectl auth can-i`. This project takes it further by deploying an actual workload under a restricted ServiceAccount and testing API calls from inside the running container — the way real observability tools, operators, and controllers authenticate against the Kubernetes API in production.

The goal is to understand not just how to write RBAC policy, but **why each design decision exists**, what happens when it is wrong, and how to debug it efficiently.

---

## Repository Structure

```
.
├── namespace.yaml          # Observability namespace definition
├── serviceAccount.yaml     # Dedicated ServiceAccount for the workload
├── role.yaml               # Namespace-scoped Role with explicit verb and subresource rules
├── rolebinding.yaml        # Binds the ServiceAccount to the Role
└── deployment.yaml         # Test workload running under the restricted identity
```

---

## Architecture.

```
observability (namespace)
│
├── log-reader-sa           ← Dedicated ServiceAccount (not default)
├── log-reader-role         ← Namespace-scoped Role (read-only, explicit subresources)
├── log-reader-binding      ← RoleBinding: attaches identity to permissions
└── testing (Deployment)    ← Live workload for real authorization validation
```

All resources are confined to the `observability` namespace. No ClusterRoles or ClusterRoleBindings are used.

---

## Permissions Design

The Role was designed around the minimum access an observability tool legitimately needs — the ability to read pod state and retrieve logs for monitoring and debugging purposes.

| Resource            | Verbs Granted          | Write Access |
|---------------------|------------------------|--------------|
| `pods`              | `get`, `list`, `watch` | None         |
| `pods/log`          | `get`                  | None         |
| `deployments`       | `get`, `list`          | None         |
| `secrets`           | —                      | Denied       |
| All other resources | —                      | Denied       |

Kubernetes RBAC is deny-by-default. Anything not explicitly listed in a Role is automatically denied — there is no inheritance, no wildcard fallthrough, and no implicit access granted by namespace membership.

---

## Core Design Decisions

### Dedicated ServiceAccount

A purpose-built `log-reader-sa` ServiceAccount was created instead of using the namespace `default`. Using the default ServiceAccount means every workload in the namespace shares the same identity, which leads to unintended permission inheritance and privilege creep. In production, every workload should have its own identity.

### Namespace-Scoped Role Over ClusterRole

Permissions were intentionally kept inside a `Role` rather than a `ClusterRole`. A ClusterRole bound with a ClusterRoleBinding grants access across every namespace in the cluster. A ClusterRole bound with a RoleBinding is namespace-scoped but still references a cluster-level object, which can create confusion and unintended reuse. Using a namespace-local Role and RoleBinding keeps the permission boundary explicit and auditable.

### Verb-Specific Authorization

Only `get`, `list`, and `watch` were granted. Write verbs — `create`, `update`, `patch`, `delete` — were deliberately excluded. This is not the default state; it must be actively enforced. RBAC does not have a concept of read-only mode at the role level — every verb must be individually declared.

### Explicit Subresource Handling

Access to the `pods` resource does not automatically grant access to `pods/log`. Subresources are treated as independent targets in Kubernetes RBAC. This is one of the most commonly misunderstood aspects of permission design. A role that grants full access to pods but omits `pods/log` will result in a 403 when any component attempts to retrieve log output. This project intentionally demonstrated this failure before correcting it.

---

## Validation Approach

Rather than relying only on dry-run permission checks, a real Deployment was created using `log-reader-sa` as its identity. From inside the running container, API calls were made directly against the Kubernetes API server to confirm enforcement behavior.

| Test Case                           | Expected Outcome | Result  |
|-------------------------------------|------------------|---------|
| List pods in namespace              | Allowed          | ✅ Pass |
| Retrieve pod logs                   | Allowed          | ✅ Pass |
| Access secrets in namespace         | Denied — 403     | ✅ Pass |
| Attempt to delete a pod             | Denied — 403     | ✅ Pass |
| Access resources outside namespace  | Denied — 403     | ✅ Pass |

This approach reflects how production workloads actually authenticate — not through a developer's kubeconfig, but through a mounted ServiceAccount token inside the pod.

---

## Failure Simulation and Debugging

To simulate a real-world misconfiguration, `pods/log` was intentionally removed from the Role rules. Any attempt to retrieve logs immediately returned a `403 Forbidden` response.

This exercise demonstrated how to differentiate between four distinct failure types that often appear identical on the surface:

- **Authentication failure** — the identity was not recognized (401)
- **Authorization failure** — the identity was recognized but the action was not permitted (403)
- **Resource not found** — the resource does not exist (404)
- **Networking or connectivity issue** — the API server was not reached at all

In a production incident, these distinctions matter significantly. A 403 means the request reached the API server and was evaluated — the workload has connectivity and a valid token, but the Role is missing a required permission. Knowing this immediately narrows the investigation to RBAC policy rather than networking, token mounting, or resource existence.

---

## Security Principles Demonstrated

**Principle of Least Privilege** — The workload was granted exactly what it needs and nothing more. No permissions were added speculatively or for future use.

**Namespace Isolation** — All resources are scoped to `observability`. No cross-namespace access is possible through this role.

**Dedicated Identity Per Workload** — Each workload carries its own ServiceAccount. Compromise of this workload does not expose permissions held by other workloads in the namespace.

**Minimal Blast Radius** — If the observability tool were compromised, an attacker would only be able to read pod metadata and log output within `observability`. No write operations, no secrets access, no cluster-wide visibility, no lateral movement through the API.

**Avoidance of Cluster-Wide Bindings** — ClusterRoleBindings grant access that persists across all current and future namespaces. By confining everything to a RoleBinding within a single namespace, the permission surface is fully contained and predictable.

---

## Key Takeaways

Every API request in Kubernetes passes through the API server's authorization layer, which evaluates four dimensions: **who** is making the request (identity), **what** they want to do (verb), **what resource** they are targeting, and **which namespace** it lives in. RBAC policy is the primary mechanism for controlling this evaluation.

Roles define what is permitted. Bindings attach identities to those permissions. Neither does anything useful without the other, and neither inherits or assumes anything that is not explicitly declared.

The most important habits this project reinforces:

- Start with no permissions and add only what is required
- Always test from inside the workload, not just from a developer's kubeconfig
- Treat subresources as separate resources in policy design
- Understand the difference between a 401, 403, and 404 before opening a ticket
- Never use the `default` ServiceAccount for workloads that need specific permissions
- Avoid ClusterRoleBindings unless cluster-wide access is genuinely required and justified

This implementation reflects the access control patterns used by real DevOps and platform engineering teams managing multi-tenant Kubernetes clusters in production.
