# KubeOrch Third-Party Integration Audit

> Audited: August 12, 2026
>
> Scope: backend, UI, CLI, documentation, browser integration surfaces, and
> automated tests on `main`

This audit distinguishes implemented integrations from CRD catalog entries and
marketing references. It should be read with [ROADMAP.md](ROADMAP.md).

## Executive Finding

KubeOrch does not currently have end-to-end Argo CD, Flux, Prometheus data-source,
Grafana, Loki, OpenCost, Git provider, or secret-provider integrations.

The visible Integrations area contains three real surfaces:

1. Container registries.
2. Alert notification channels.
3. A seeded CRD **plugin** catalog.

Registries and notifications have meaningful backend behavior but important
security, authentication, tenancy, retry, and test gaps. The plugin catalog
contains 57 hard-coded operator/product definitions. Enabling one only exposes
generic node forms; it does not connect to, install, discover, validate, or
observe the named product.

Prometheus is especially ambiguous:

- KubeOrch exposes its own `/metrics` endpoint for a Prometheus server to scrape.
- Cluster CPU/memory totals use Kubernetes Metrics API/metrics-server.
- A Prometheus Operator CRD definition exists in the plugin catalog.
- KubeOrch does **not** connect to or query a Prometheus data source.

Those are three different capabilities and should not be marketed as one
integration.

## Maturity Scale

| Level | Meaning |
| --- | --- |
| 0: Mention | Name, icon, docs, or roadmap only |
| 1: Catalog | Static definition can appear in UI or generate an artifact |
| 2: Connected | Credentials/discovery and real authentication test work |
| 3: Contextual | External objects, health, and relationships map into applications/canvas |
| 4: Operable | Supported actions, audit, failure handling, and end-to-end tests work |

No audited third-party integration currently reaches Level 4.

## Current Integration Matrix

| Integration | Current level | What works | Critical gap |
| --- | --- | --- | --- |
| Kubernetes API | 3, partial operations | Five credential modes, encrypted cluster credentials, inventory, direct apply, resource watchers, Pod logs/exec, Metrics API | Hosted agent absent; coverage and compatibility are incomplete; no broad cluster E2E suite |
| Docker Hub/GHCR registries | 2, unreliable test | Encrypted credentials, UI CRUD, build/push path, imagePullSecret generation | A `401` is accepted as success, so invalid credentials can be marked connected |
| Amazon ECR | 2 | SDK token request, encrypted credentials, build/push credential path | No LocalStack/real-provider E2E test, workspace scope, rotation, or workload identity |
| GCR/Artifact Registry | 1-2 | Service-account JSON shape validation and Docker credential generation | No Google OAuth/token exchange or authenticated registry operation in connection test |
| Azure ACR | 1-2 | Configuration and endpoint reachability | Client credentials are not used in the connection test; `401` can be reported as success |
| Custom registry | 1-2 | Basic-auth request and Docker credential generation | `401` can be reported as success; no TLS/CA policy or authenticated repository check |
| Slack/Discord/Teams | 2 | Webhook formatting, test send, alert dispatch | Credentials stored and returned in plaintext; no application/canvas context, delivery log, retry policy, encryption, or E2E tests |
| Telegram/PagerDuty | 2 | Provider-specific API payloads, test send, alert dispatch | Same context, credential, and delivery reliability gaps |
| Generic webhook | 2 | Custom headers and alert payload dispatch | No application/canvas context; plaintext secrets, SSRF/egress risk, no signing, retry/backoff, or delivery history |
| Git repository import | 2, narrow | Clone public GitHub/GitLab/generic URLs; parse Compose; build source with Nixpacks | Not a GitHub/GitLab App; no repository picker, webhook, commit status, PR, or GitOps flow |
| GitHub Actions/GitLab CI | 0 | KubeOrch's own repositories use CI, but the product exposes no customer pipeline adapter | No App/OIDC exchange, reusable action/component, signed webhook, run status, artifact handoff, deployment status, or release correlation |
| Jenkins/generic CI | 0 | No product integration | No scoped API contract, webhook signature/replay protection, status callback, artifact attestation, or canvas/release correlation |
| OAuth/OIDC login | 2 | Configured login providers and callback/exchange flow | Not workspace enterprise identity; no SAML, SCIM, groups, or provider management UI |
| Argo CD | 1 | Static Application CRD form can be enabled | Generic execution assumes `<group>/v1`, which is incompatible with `argoproj.io/v1alpha1` Applications; no discovery, API connection, health/sync mapping, actions, or canvas linking |
| Flux | 1 | Static GitRepository/Kustomization forms | No discovery, source/controller health, reconciliation mapping, or canvas linking |
| Prometheus | 1 | KubeOrch scrape endpoint; Prometheus Operator CRD forms | No Prometheus connection, auth, query API, series mapping, dashboards, alerts import, or canvas metrics |
| Grafana | 1 | Grafana Operator CRD forms | No Grafana API, data sources, dashboard linking/import, annotations, or canvas context |
| Loki | 1 | Loki Operator CRD form; direct Kubernetes Pod logs exist separately | No Loki query/client, tenant/auth, labels, cross-pod search, retention, or canvas correlation |
| OpenTelemetry | 1 | Operator CRD forms | No collector discovery, OTLP integration, trace/log/metric querying, or topology mapping |
| OpenCost | 0 | Roadmap/research only | No detection, API client, allocation labels, mapping, health, or UI |
| Kubecost | 1 | Static catalog item labelled Cost Analyzer | No verified Kubecost API/CRD contract or cost data path |
| External Secrets/Vault/Sealed Secrets | 1 | Static CRD forms | No provider connection, served-schema discovery, status, reference mapping, or secret lifecycle |
| Istio/Linkerd/Cilium | 1 | Static CRD forms | No control-plane discovery, traffic/health API, service graph, policy outcome, or version compatibility |
| Velero | 1 | Static Backup/Schedule forms | No backup location, status, restore, protection coverage, or canvas/application mapping |
| Kyverno/Gatekeeper | 1 | Static policy forms | No policy report discovery, admission/preflight result, exceptions, or plan gating |

## CRD Extension Catalog Findings

The current catalog seeds 57 definitions and approximately 73 generic node
types. This breadth is misleading because the runtime model is not schema-aware.

Enabling an entry:

1. Stores a per-user enabled flag.
2. Adds the entry's hard-coded fields to `/templates`.
3. Adds a generic node to the authoring palette.
4. On run, synthesizes a CRD and applies it.

It does not:

- Check whether the CRD or controller exists.
- Detect the served group/version/kind or controller version.
- Validate fields against the cluster's OpenAPI schema.
- Install or upgrade the operator.
- Discover existing custom resources.
- Read conditions or operator-specific health.
- Watch the custom resource after apply.
- Define relationships between extension and core nodes.
- Test compatibility against any named project.

The generator forces `apiVersion: <group>/v1` and derives kind/spec from display
metadata. Many real CRDs use versions such as `v1alpha1`, `v1beta1`, or nested
spec structures, so successful generation cannot be assumed. Catalog versions
are fixed strings rather than discovered compatibility ranges.

Recommendation: rename the feature to **Extensions**, hide unvalidated entries
behind an experimental label, generate generic forms from the cluster's served
schema, and build explicit adapters only for products that need health, actions,
or relationships.

## Canvas Auto-Linking: Current State

### What works

Hand-created canvas edges currently support these directed relationships:

- Ingress -> Service.
- Service -> Deployment/StatefulSet/DaemonSet.
- ConfigMap/Secret -> Deployment/StatefulSet/Job/CronJob/DaemonSet.
- PVC -> Deployment/StatefulSet.
- HPA -> Deployment/StatefulSet.
- NetworkPolicy -> selected workloads.

Creating an edge auto-populates selected fields such as service selectors,
Ingress backends, mounts, scale targets, and policy selectors. Docker Compose
import also generates suggested edges for services, configuration, secrets, and
volumes.

Workflow status is streamed through SSE and merged into canvas node data. The UI
already has detailed status panels for several built-in resources.

### What does not work

- Enabling a third-party extension does not create any canvas relationship.
- Existing cluster resources are not reconstructed into an application canvas.
- Service selectors are not resolved through EndpointSlices for canvas linking.
- Owner references do not collapse Deployment -> ReplicaSet -> Pod lineage.
- Argo CD/Flux ownership and Git revision are absent.
- Route status, observed traffic, policy decisions, cost, metrics, and traces are
  absent from edges.
- Plugin/custom-resource status is not watched by the live workflow watcher.
- Manual visual edges are not distinguished from relationships verified in the
  cluster.

The roadmap's relationship engine should model four independent facts:

1. **Declared:** a spec references or selects another object.
2. **Resolved:** Kubernetes/controllers resolved that relationship.
3. **Observed:** a telemetry source saw traffic or activity.
4. **Owned:** an owner/controller or delivery system manages the object.

## Kubernetes Coverage Findings

### Authored and executed today

Twelve built-in templates are implemented:

- Deployment, StatefulSet, DaemonSet.
- Service and Ingress.
- ConfigMap, Secret, PersistentVolumeClaim.
- Job and CronJob.
- HorizontalPodAutoscaler and NetworkPolicy.

Secrets are handled better than the general plugin model: only key names are
stored in workflow data and values are passed at run time. This still needs
external secret-provider references, redaction tests, and safe hosted handling.

### Inventory today

General resource synchronization covers Deployment, Pod, Service, StatefulSet,
ConfigMap, Secret metadata, Ingress, Job, CronJob, DaemonSet, HPA,
NetworkPolicy, Node, and Namespace. It does not currently synchronize PVCs even
though workflow execution/watch and cluster aggregate metrics have PVC-specific
code.

Secret synchronization intentionally omits values and stores metadata only.

### Missing high-value application context

- Gateway API resources and route/controller conditions.
- EndpointSlices and ready/serving/terminating backends.
- ReplicaSet/Pod ownership as collapsed workload children.
- Kubernetes Events and condition timelines.
- PVC/PV/StorageClass/CSI and VolumeSnapshot relationships.
- ServiceAccount, Role, RoleBinding, and workload identity.
- PodDisruptionBudget, ResourceQuota, and LimitRange.
- ExternalSecret/SecretStore, Certificate/Issuer, and safe secret references.
- VPA, KEDA, and progressive delivery resources.
- Desired/Git/live drift and delivery ownership.

These are scheduled explicitly in the six-month roadmap. Not every object
should become a top-level canvas node; generated children and cluster policy
belong in collapsed or contextual views.

## Metrics And Observability Findings

- `/metrics` exports KubeOrch process/API metrics for scraping.
- Cluster overview fetches node usage from `metrics.k8s.io/v1beta1` when
  metrics-server is available and falls back to allocatable/capacity estimates.
- The resource metrics endpoint explicitly returns a cluster-level placeholder;
  its type and namespace filters are TODOs.
- Storage percentage compares requested PVC capacity with node ephemeral-storage
  capacity. These are different concepts, so the resulting percentage should
  not be presented as real storage utilization.
- Pod logs stream directly from Kubernetes and are not a Loki integration.
- No traces, RED metrics, service-level objectives, or observed traffic graph
  exist.

Recommended sources:

- Kubernetes watches/events for rollout and conditions.
- EndpointSlices for resolved Service backends.
- Prometheus HTTP API for time-series overlays.
- OpenCost API for allocation.
- Cilium Hubble or OpenTelemetry/service-mesh telemetry for observed traffic.
- Loki or an OpenTelemetry-compatible backend for retained cross-pod logs.

## Security And Reliability Findings

### Notification credentials

Webhook URLs, custom headers, Telegram bot tokens, and PagerDuty routing keys are
stored directly in `notification_channels.config` and returned through list/get
API responses. They are not encrypted or redacted. Generic webhook destinations
also need an outbound SSRF policy, URL validation, optional signing, bounded
timeouts, retry/backoff, idempotency, and delivery logs.

### Registry connection tests

Docker Hub, GHCR, ACR, and custom registry tests accept an HTTP `401` as success.
This confirms endpoint reachability, not valid credentials. GCR validation only
checks JSON fields. Each test should perform the provider's token flow and a
least-privilege authenticated operation such as repository/catalog access.

### Integration tenancy

Container registries are currently global/admin-managed rather than scoped to a
workspace. Notification channels are user-scoped. The hosted product needs a
consistent workspace ownership model, environment availability, secret store,
rotation policy, and audit trail for every integration.

### Tests

There are no backend integration-specific tests for registries, notifications,
Argo CD, Flux, Prometheus, Grafana, Loki, or the CRD generator. The UI plugin
store test mocks the service and verifies only local state. No disposable
third-party stack is installed in CI.

## Target Integration Architecture

Create one `IntegrationConnection` contract with:

- `workspaceId`, type, name, endpoint/discovery mode, environment availability.
- Encrypted credential reference rather than provider secrets in the document.
- Discovered version, capabilities, permissions, objects, and last successful
  handshake.
- Health state, error reason, freshness, retry schedule, and compatibility
  result.
- Canvas mapping rules, supported actions, deep links, and audit policy.
- Adapter version and migration/deprecation state.
- For inbound webhooks: provider signature validation, replay protection,
  idempotency key, delivery history, and bounded payload/timeout policy.
- For outbound callbacks: SSRF-safe URL validation, DNS/IP revalidation, egress
  allow/deny policy, bounded timeouts, retry/backoff, idempotency, optional
  signing, and delivery history.

Adapters run through the outbound agent when the endpoint is private or
in-cluster. Cloud may query public SaaS APIs directly when policy permits it.
The UI reads normalized integration status through KubeOrch APIs and does not
embed provider credentials or call private endpoints from the browser.

## Recommended Implementation Order

1. Repair secret storage, workspace ownership, registry auth tests, and the
   integration health model.
2. Build the agent and disposable adapter test harness.
3. Ship OpenCost, Prometheus, and Argo CD as the first complete read adapters.
4. Add Flux and GitHub/GitLab delivery.
5. Add Loki/OpenTelemetry and optional Hubble traffic.
6. Add secret-provider, policy, certificate, and backup adapters.
7. Convert static CRD definitions to discovery/schema-driven Extensions and
   validate only a small supported set.

## Research Basis

- Prometheus exposes supported instant and range queries under its stable HTTP
  API: <https://prometheus.io/docs/prometheus/3.5/querying/api/>.
- Argo CD exposes Application APIs and treats sync and health as distinct
  product states: <https://argo-cd.readthedocs.io/en/latest/developer-guide/api-docs/>
  and <https://argo-cd.readthedocs.io/en/release-3.0/core_concepts/>.
- OpenCost supports allocation queries by Kubernetes dimensions and provides an
  MCP server: <https://opencost.io/docs/integrations/api/> and
  <https://opencost.io/docs/integrations/mcp/>.
- EndpointSlices are the source of truth for resolved Service backends and their
  serving/readiness conditions:
  <https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/>.
- Gateway API models weighted HTTP backends for canary and blue-green traffic:
  <https://gateway-api.sigs.k8s.io/guides/user-guides/traffic-splitting/>.
- Hubble can discover L3/L4/L7 service dependencies from observed traffic:
  <https://docs.cilium.io/en/stable/observability/hubble/>.
- Grafana's public dashboard workflow supports import by URL/ID or JSON, the
  useful interaction model for KubeOrch blueprints:
  <https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/import-dashboards/>.
- Artifact Hub demonstrates versioned OCI packages, verified publishers,
  ownership metadata, and recurring security reports:
  <https://artifacthub.io/docs/topics/repositories/helm-charts/> and
  <https://artifacthub.io/docs/topics/security_report/>.
- GitHub reusable workflows can use OIDC identity claims instead of shared
  long-lived deployment credentials:
  <https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-with-reusable-workflows>.
- BuildKit supports remote builders, rootless execution, worker resource and
  garbage-collection limits, and image attestations:
  <https://docs.docker.com/build/builders/>,
  <https://docs.docker.com/engine/security/rootless/>,
  <https://docs.docker.com/build/buildkit/configure/>, and
  <https://docs.docker.com/build/metadata/attestations/>.

## Conclusion

KubeOrch has useful Kubernetes execution, live node status, registry, alert, and
canvas-linking foundations. Its third-party breadth is currently catalog breadth,
not integration depth. The product should make a small set of adapters excellent
and visible on the living canvas, then let the same tested contract expand the
ecosystem.
