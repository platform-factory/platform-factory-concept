# The approval boundary: where a change lives and who approves it

As of 2026-11-28. Solid arrows are the paths a change takes to the cluster;
dotted arrows are a team trying to make a route or a raw cloud resource
itself, and what refuses it. "By design" is what
[ADR-0001](../adr/0001-repo-boundary-is-approval-boundary.md) and the
CODEOWNERS files say; "GitHub requires" is what the repo's ruleset enforces.

```mermaid
graph TD
  T["A team's change"]
  SVC["The service's own repo: code, k8s/ manifests, claims.yaml"]
  SYS["systems repo: one tenant file per System"]
  EDGE["edge-config repo: one file per route; the route files check must pass"]
  A1["By design the team approves. GitHub requires no approval"]
  A2["By design the platform team approves. GitHub requires no approval"]
  A3["internal/: by design the platform team. GitHub requires no approval"]
  A4["external/ and .github/: GitHub requires one approval from the security team"]
  PC["platform-config: the charts and Kyverno policies. GitHub requires no approval"]
  ARGO["Argo CD renders the platform's charts and applies the result"]
  PROJ["The tenant's Argo CD project refuses Config Connector, Ingress, Gateway API and GKE networking kinds from k8s/"]
  RBAC["Kubernetes RBAC: the platform binds the team to admin in its own namespace only"]
  KYV["Kyverno refuses route objects, LoadBalancer and NodePort Services, and Cloud SQL, IAM and Artifact Registry objects made by hand in a tenant namespace"]

  T --> SVC
  T --> SYS
  T --> EDGE
  SVC --> A1
  SYS --> A2
  EDGE --> A3
  EDGE --> A4
  A1 --> ARGO
  A2 --> ARGO
  A3 --> ARGO
  A4 --> ARGO
  PC --> ARGO
  SVC -.->|"a route or cloud resource in k8s/"| PROJ
  T -.->|"the same with kubectl"| RBAC
  RBAC -.->|"inside its own namespace"| KYV
```

The figure shows the three places a team's change can live, the approval
each needs, and the three refusals behind the route and cloud-resource rules:
the tenant's Argo CD project for what arrives by git, Kubernetes RBAC for
anything outside the team's own namespace, and Kyverno for what a team makes
with `kubectl` inside it. It does not show separated duties: one person holds
every role, and the only approval GitHub requires here, security's on
edge-config's `external/` and `.github/`, is given by that same person. It
also does not show an admission rule behind each approval: the cluster does
not check that a merged change was approved, and platform-config itself,
which holds the policies and the mapping from a route's folder to its
exposure, requires no approval.

Checked on 2026-11-28 against:

- the rulesets, read with `gh api repos/platform-factory/<repo>/rules/branches/main`
  for edge-config, systems, platform-config and svc-hello (svc-hello's
  requires the `go-test` check and no approval, before the agent
  experiment's switch-on);
- the CODEOWNERS files of
  [edge-config](https://github.com/platform-factory/edge-config/blob/b1c3f99dd82f/.github/CODEOWNERS)
  and [systems](https://github.com/platform-factory/systems/blob/338121729e04/.github/CODEOWNERS);
- platform-config's
  [`kyverno/policies`](https://github.com/platform-factory/platform-config/tree/b6ec26084c75/kyverno/policies),
  [`charts/system/templates/argocd.yaml`](https://github.com/platform-factory/platform-config/blob/b6ec26084c75/charts/system/templates/argocd.yaml#L32-L83)
  (the tenant project's blacklist) and
  [`charts/system/templates/access.yaml`](https://github.com/platform-factory/platform-config/blob/b6ec26084c75/charts/system/templates/access.yaml#L5-L32)
  (the team's `admin` binding, in its namespace only).
