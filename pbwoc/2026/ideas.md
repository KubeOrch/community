# PBWoC 2026 Project Ideas (Proposal)

These are the Option A and Option B projects KubeOrch has proposed for
[Point Blank Winter of Code 2026](README.md). They apply only if KubeOrch is
selected (announced by PBWoC on 14 December).

Each idea describes the problem, what "done" looks like, where the relevant code lives,
warm-up tasks for the December contribution window, and the open questions to settle at
kickoff. **How to get there is up to you.** Breaking the work into small, mergeable PRs
and planning it across the four and a half week coding period (9 Jan to 10 Feb) is part of
the project, and your plan is agreed with your mentor in the kickoff call. A smaller scope
finished well is better than a large one left half done.

Two things that apply to every project:

- KubeOrch has two graph models. **Workspace workflows** are drawn and edited in the
  workflow canvas. **Applications** hold a desired state that KubeOrch renders into
  manifests and shows on the application canvas. Know which one your project touches.
- Every new API route must be registered in the route-scope and token-scope maps under
  `core/middleware/` and documented in `core/docs/openapi.yaml`. CI checks this.

---

## Option A: Build a feature inside KubeOrch

### A1. Gateway API routing on the canvas

**Difficulty:** medium to hard · **Repos:** core, ui, docs · **Skills:** Go templates,
Kubernetes [Gateway API](https://gateway-api.sigs.k8s.io/), React/ReactFlow

**The problem.** Ingress NGINX was retired in March 2026, and the Kubernetes project
recommends the Gateway API as the way forward for routing traffic into a cluster. KubeOrch
can only author the classic `Ingress` today. There is no template, canvas node, export
support, or access-scope support for Gateway API kinds, so users can't design modern routing
(host and path matches, weighted canary splits) in KubeOrch.

**What done looks like**
- A user can add an `HTTPRoute` to the workflow canvas, connect it to Services, and configure
  hostnames, path and header matches, `parentRefs`, and weighted backends (for example a
  90/10 canary). Links survive saving and reopening the canvas.
- Invalid values (out-of-range weights, unknown match types, broken backend references) are
  rejected when the workflow is saved and when manifests are exported.
- Applications containing `HTTPRoute` export valid `gateway.networking.k8s.io/v1` YAML, and
  namespace-restricted members can work with them like any other kind.
- Existing Ingress authoring keeps working unchanged.
- Templates have render tests, and a docs guide shows how to move from Ingress to HTTPRoute.

**Where the code lives**
- Templates and template engine: `core/templates/core/` (12 kinds, no Gateway API yet), `core/pkg/template/`
- Export allowlist and apiVersion mapping: `core/services/application_delivery_service.go`
- Access-scope kind and apiVersion allowlists: `core/middleware/resource_access_scope.go`
- Saved-workflow field schema per kind: `core/services/workspace_workflow_graph.go`
- Canvas node registry and connection rules: `ui/components/workflow/WorkflowCanvas.tsx`,
  `ui/lib/workflow-graph.ts`, node settings in `ui/components/workflow/settings/`

**December warm-ups**
- Add render tests for the Ingress template (there are no template render tests yet).
- Add a unit test for path editing in the Ingress settings panel (`IngressSettings.tsx`).
- Docs: document which Ingress fields the canvas supports and which are template-only (annotations, labels).

**Open questions for kickoff**
- Is `Gateway` a canvas node, or a shared resource (usually owned by a platform team in
  another namespace) that `HTTPRoute` points at through `parentRefs`?
- The old workflow executor is retired, so a drawn workflow is not turned into YAML today.
  Is a YAML preview from the workflow canvas in scope, or is export only through applications?
- Which Gateway API feature set do we target (Standard channel only?)

**Out of scope:** applying routes to a live cluster, installing Gateway API CRDs or a gateway controller.

---

### A2. Application intent checks

**Difficulty:** medium to hard · **Repos:** core, ui · **Skills:** Go, Kubernetes object
model (selectors, ports, references), table-driven tests, some React

**The problem.** KubeOrch already produces deterministic findings for an application
(the Insights engine behind the application's explain and diagnose views), but nothing checks
how the resources *inside* an application relate to each other. A Service whose selector
matches nothing, an Ingress pointing at a port that doesn't exist, or a Deployment mounting
a ConfigMap that isn't there all pass silently and only fail once they reach a cluster. The
older per-resource validator in `core/pkg/validator` was only used by the retired workflow
executor and no longer runs.

**What done looks like**
- A set of offline rules runs over an application's rendered manifests, with no cluster
  access, and produces findings in the existing `InsightFinding` shape (stable code,
  severity, summary, evidence pointing at the component).
- The rules catch at least broken references (Service selector matches no workload, Ingress
  points at a missing Service or port, HPA targets a missing workload, mounts of ConfigMaps,
  Secrets, or PVCs that aren't in the application) and risky configuration (no resource
  limits or probes, `:latest` or untagged images, Secret data that slips past the save-time
  filter, without ever echoing the value).
- StatefulSet, Ingress, and PVC are covered as well as Deployments.
- Findings are available from a read-only API and shown in the application's Insights panel
  and as badges on the application canvas.
- Every rule has tests and is documented.

**Where the code lives**
- Existing findings model and engine: `core/models/readonly_context.go` (`InsightFinding`),
  `core/services/readonly_context_service.go` (`Insights`)
- Rendered application manifests: `core/services/application_delivery_service.go` (`Manifests`)
- Save-time sensitive-key filter: `core/services/environment_application_service.go`
- Image reference parsing already used by imports: `core/services/workspace_import_analyzer.go`
- UI: `ui/components/workspace/ApplicationInsightsPanel.tsx`, `ui/components/workspace/ApplicationCostCanvas.tsx`

**December warm-ups**
- Extract the canvas connection rules from `WorkflowCanvas.tsx` into a typed table in
  `ui/lib/workflow-graph.ts`, with tests in `ui/lib/workflow-graph.test.ts`.
- Add tests for the existing Insights findings in `core/services/readonly_context_service_test.go`
  so each finding code is covered.
- Docs: write a short reference of the finding codes KubeOrch emits today.

**Open questions for kickoff**
- Should the checks run only on application desired state, or also on saved workflows? (The
  rules are written differently for each, so this needs an answer before work starts.)
- New endpoint, or a new mode on the existing Insights endpoint?
- Which severities, if any, should block export?

**Out of scope:** checks that need a live cluster, and wiring results into Plans and Approvals.

---

## Option B: Integrate an open-source project with KubeOrch

### B1. Prometheus metrics on the canvas

**Difficulty:** medium · **Repos:** core, ui, docs · **Integrates:**
[Prometheus](https://prometheus.io/) (Apache-2.0) · **Skills:** Go (`net/http`, JSON),
PromQL basics, React

**The problem.** Most Kubernetes clusters already run Prometheus, but KubeOrch can't read
from it. It only exposes its own `/metrics` endpoint. Users who see their application on
the KubeOrch canvas have to switch to another tool to see whether it's healthy.

**What done looks like**
- A user can add a read-only Prometheus connection (URL plus optional basic or bearer auth).
  KubeOrch verifies it and shows the server version, following the same safety rules as the
  existing OpenCost integration (HTTPS, allowlisted hosts, no redirects, bounded requests).
  Integration errors are provider-neutral instead of OpenCost-specific.
- Each workload node on the application canvas shows a small CPU, memory, and restart
  sparkline for the last hour, with an "as of" timestamp. Missing data shows "no data", never a fake zero.
- Metrics are matched to *this application's* workloads through the `kubeorch.io/*` labels
  KubeOrch puts on exported manifests, joined through kube-state-metrics pod labels. The
  required kube-state-metrics setting is documented.
- The adapter is tested with recorded responses over a local TLS test server, plus an
  optional test against a real Prometheus. A docs guide explains setup.

**Where the code lives**
- The OpenCost adapter, which is the pattern to follow: `core/services/opencost_adapter.go`, `core/docs/OPENCOST.md`
- Connection store, adapter interface, and check-error handling: `core/services/integration_connection_service.go`,
  `core/services/integration_connection_lifecycle.go`, `core/docs/integration-connections.md`
- The application-scoped costs endpoint, which is the pattern for a metrics endpoint: `Costs` in
  `core/services/application_delivery_service.go`
- UI: `ui/components/integrations/IntegrationConnectionsPanel.tsx` and `ui/lib/integration-connections.ts`
  (both OpenCost-only today), `ui/components/workspace/ApplicationCostCanvas.tsx`

**December warm-ups**
- Add recorded Prometheus API JSON fixtures and a parser for `/api/v1/status/buildinfo` (pure Go, no network).
- Refactor `IntegrationConnectionsPanel` so provider-specific fields come from a small provider registry (no behavior change).
- Docs: explain the difference between "KubeOrch exposes `/metrics`" and "KubeOrch queries Prometheus".

**Open questions for kickoff**
- Allowed outbound hosts: one shared allowlist for all integrations, or a Prometheus-specific setting like OpenCost's?
- Which API token scope gates reading metrics? (Needed as soon as the endpoint is added.)

**Out of scope:** arbitrary PromQL from the browser, alerting, writing to Prometheus, and
new charting libraries. Grafana is not part of this project.

---

### B2. cert-manager TLS health on Ingress nodes

*Alternate project: runs only if there is mentor capacity after B1.*

**Difficulty:** medium · **Repos:** core, ui, docs · **Integrates:**
[cert-manager](https://cert-manager.io/) (Apache-2.0, CNCF graduated) · **Skills:** Go,
Kubernetes API and CRDs, TLS basics, React

**The problem.** Expired or failed-to-renew TLS certificates are a common cause of outages,
and public certificate lifetimes keep getting shorter. KubeOrch shows an application's
Ingresses but says nothing about whether their certificates are healthy.

**What done looks like**
- On the application canvas, an Ingress with TLS shows a badge: *valid until 14 Feb, renews
  15 Jan*, red *not ready* with a short reason, or amber *expires in under 14 days*.
- The direct cluster reader can read cert-manager `Certificate` objects, read-only, and
  returns only the fields it needs (ready state, reason, expiry, renewal time).
- A missing permission or a cluster without cert-manager shows up as "not available" for
  that kind and never breaks the rest of the cluster inventory.
- An application-scoped API links the application's Ingress TLS secret names to observed
  Certificates.
- It is tested with recorded objects plus an optional test against a disposable kind cluster
  with cert-manager, and a docs guide lists the read-only RBAC it needs.

**Where the code lives**
- Community direct cluster reader and its field projection: `core/services/direct_cluster_transport.go`,
  `core/services/direct_cluster_projection.go`, `core/services/workspace_direct_cluster_service.go`
- Docs: `core/docs/direct-cluster-ownership.md`, `docs/src/content/docs/guides/direct-inventory.md`
- UI: `ui/components/workspace/ApplicationCostCanvas.tsx`

**December warm-ups**
- Convert the direct reader's projection tests into a table-driven suite (`core/services/direct_cluster_transport_test.go`).
- Recorded `Certificate` fixtures (ready, not ready, expiring) and Go types, with no wiring.
- Docs: add a YAML example of the read-only Role a KubeOrch direct connection needs.

**Open questions for kickoff**
- Confirm that the direct reader may read cert-manager Certificates, read-only, and which status fields it may return.
- Should the Ingress TLS secret names come from the application's desired state, or should
  the reader also read Ingresses from the cluster?

**Out of scope:** issuing, renewing, or deleting certificates, reading cluster-scoped
`ClusterIssuer` status, and clusters connected through the agent (direct connections only).
