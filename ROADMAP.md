# KubeOrch Six-Month Product Roadmap

> Last updated: August 12, 2026
>
> Window: August 12, 2026 through January 31, 2027
>
> Status: Proposed client-onboarding plan based on the August product and
> integration audits
>
> Planning assumption: 1-3 active maintainers. Scope is controlled through
> release gates. A feature is not shipped because a screen or catalog entry
> exists; it must work against a supported external system in an automated test.

See [PRODUCT_AUDIT_2026-08.md](PRODUCT_AUDIT_2026-08.md) and
[INTEGRATION_AUDIT_2026-08.md](INTEGRATION_AUDIT_2026-08.md) for the evidence
behind this roadmap.

## Six-Month Objective

By January 31, 2027, KubeOrch will be a client-usable application delivery and
operations workspace for Kubernetes. A platform team should be able to:

1. Create a governed workspace and securely connect a cluster.
2. Import an existing application or start from a public blueprint.
3. See its desired, Git, and live topology on one canvas.
4. Validate and review a deployment plan before making changes.
5. Deliver directly or through Argo CD/Flux.
6. Observe health, rollout, routes, logs, traffic, policy, storage, and cost in
   application context.
7. Ask AI to explain or propose a bounded change without bypassing approval,
   authorization, or audit.

The commercial goal is to onboard design partners in the first month, not to
wait six months before speaking to clients.

## Product Position

KubeOrch is the **living application map for Kubernetes**: a canvas-first,
API-first control plane that connects application design, delivery, live state,
traffic, cost, and remediation.

The canvas is not only a manifest editor. It has five product modes over the
same application graph:

- **Design** - author or import components and inspect generated manifests.
- **Live** - rollout, readiness, restarts, events, drift, and data freshness.
- **Traffic** - declared routes, resolved backends, observed flows, latency,
  errors, and traffic splits.
- **Cost** - current allocation, idle share, efficiency, and change over time.
- **Change** - desired-to-Git-to-live diff, risk, approvals, rollout, and
  rollback.

AI is contextual to these modes. It explains selected nodes, edges, failures,
cost changes, and diffs; it is not a disconnected chat product.

## Product And Commercial Boundaries

### Community

Community remains a complete self-hosted product:

- Canvas, YAML, and structured authoring.
- Import/export, validation, direct apply, and GitOps delivery adapters.
- Direct kubeconfig connection and the optional outbound cluster agent.
- Live topology, logs, integration adapters, OpenCost, CLI, MCP, and the open
  KubeOrch skill.
- Public blueprint consumption and publishing.

### Cloud Preview

Cloud adds managed operations and collaboration:

- Hosted workspaces, membership, backups, upgrades, quotas, and support.
- Outbound cluster-agent connectivity without an inbound firewall rule.
- Managed API and MCP endpoints, retention, integration credentials, and
  operational telemetry.

### Enterprise Preview

The first-month preview is intentionally narrower than the eventual enterprise
edition. It is enough to onboard serious design partners:

- Workspace isolation and owner/admin/operator/viewer roles.
- Environment and namespace scopes.
- Scoped personal access tokens and service accounts.
- Immutable deployment and administrative audit events.
- Approval-required production changes.
- OIDC, secret redaction, agent permission preview, and exportable evidence.

Advanced SAML/SCIM, custom roles, SIEM export, customer-managed keys, HA,
air-gap, data residency, and formal support SLAs remain six-month depth work.

## Control Plane And Cluster Agent

The KubeOrch Platform API is the only product interface for the UI, CLI, skill,
Claude, and MCP. A small Helm-installed connector provides the outbound mTLS
network path and live observation for private clusters; it is a transport and
watcher, not a second state owner. An optional short-lived Kubernetes-compatible
proxy can support human tooling, but AI clients use product-level operations only.

```text
UI / CLI / Skill / MCP -> KubeOrch Platform API
                              |
                 scoped command/status channel
                              |
                   outbound mTLS connector
                              |
                       Kubernetes API
```

The canvas JSON is the versioned **desired application state**. Delivery state
(plan, approval, Git commit, apply operation) and observed state (health, drift,
events, cost, traffic) are separate projections. Connector watches update the
observed projection, so UI, CLI, and AI remain synchronized whether delivery is
through GitOps or direct apply.

The first connector uses native discovery, list/watch, dry-run/apply, logs, and
events APIs, with generated capability profiles:

- **Observe** - approved get/list/watch; production default with GitOps.
- **Operate** - Observe plus approved apply/patch/delete for development or
  explicitly enabled workspaces.
- **Troubleshoot** - temporary logs/exec permissions requiring approval and
  expiry.

Secret values are never synchronized to Cloud by default. Commands expire,
disconnects show stale data, and expired mutations are not replayed.

## What Counts As An Integration

Every integration must implement the same operational contract:

1. Configure credentials or discover an in-cluster endpoint safely.
2. Test authentication, not only network reachability.
3. Discover version, capabilities, permissions, and relevant objects.
4. Report healthy, degraded, disconnected, unauthorized, and unsupported states.
5. Map external objects and relationships into the application model.
6. Surface useful actions and deep links in the canvas/application workspace.
7. Redact and encrypt credentials, rotate/revoke them, and write audit events.
8. Pass a disposable end-to-end compatibility test.
9. Secure inbound and outbound webhooks with signature validation, replay and
   SSRF protection, egress policy, bounded timeouts, retry/backoff,
   idempotency, and delivery history where the adapter uses webhooks.

The current CRD plugin catalog does not meet this definition and must be renamed
to **Extensions** until individual adapters pass the contract.

## Month 1: Client Preview

**Dates:** August 12-September 11, 2026

**Outcome:** Three invited design partners can access a hosted preview, connect
a non-production cluster securely, see live applications and cost, and use a
read-only AI assistant under an auditable workspace identity.

### Enterprise and hosted foundation

- Add Beta `Workspace`, `Membership`, `Environment`, `Application`, `Release`,
  `Artifact`, `Plan`, `Approval`, `AuditEvent`, and `IntegrationConnection`
  contracts under `/v1/api/`, with compatibility tests before UI, CLI, MCP, or
  Cloud consumers depend on them. Artifact registration accepts immutable image
  digests and evidence references; it does not trigger an implicit deployment.
- Enforce workspace ownership in repositories, caches, SSE streams, background
  jobs, and integration lookups; add negative authorization tests.
- Add owner/admin/operator/viewer roles plus environment and namespace scopes.
- Add scoped API tokens shown once and stored hashed, with expiry, last-used,
  rotation, and revocation.
- Produce an immutable audit event for login, token, integration, cluster,
  plan, approval, apply, exec, secret-reference, AI, and admin actions.
- Replace terminal WebSocket query-string JWTs with short-lived,
  audience-bound, single-use session tickets with expiry and replay protection;
  keep Cloud terminal/exec disabled until this gate passes.
- Package the outbound agent as a signed multi-architecture Helm chart with an
  RBAC preview before install, mTLS registration, heartbeat, and revocation.
- Stand up one Cloud preview environment with backups, restore test, error
  tracking, usage limits, status page, and a manual onboarding runbook.

### AI preview

- Publish `kubeorch-skill` v0.1 as an open, versioned skill for explaining and
  generating KubeOrch application artifacts.
- Add read-only `orchcli mcp serve` tools for application, cluster, rollout,
  event, log-tail, and cost context.
- Add contextual **Explain** and **Diagnose** actions for a selected canvas node
  or failed rollout.
- Redact Secrets and tokens, label untrusted log/manifest content, and audit all
  context retrieval. AI cannot apply changes in Month 1.

### FinOps preview

- Detect an existing OpenCost installation and verify its API version.
- Query allocation data rather than implementing a cost engine.
- Add stable application, environment, component, release, and workspace labels
  to KubeOrch-managed resources.
- Show application current cost, seven-day change, and request-versus-usage
  efficiency with query window and pricing source.
- Show cost on canvas nodes; estimates and observed cost must be visually and
  semantically distinct.

### Trust blockers

- Fix the UI/Core/Compose port and browser API URL contract.
- Publish and smoke-test `linux/amd64` and `linux/arm64` images, including the
  `cli#47` path.
- Remove or label unsupported landing claims and CLI examples.
- Follow `RELEASE_PROCESS.md`: review dependency updates and security scans and
  close critical/high-priority release blockers. Any exceptional security risk
  acceptance must record approver, owner, expiry, compensating controls, and
  supporting evidence.
- Encrypt notification credentials and stop returning secrets from list/get
  APIs.
- Disable the current in-process source builder in Cloud. Constrain build and
  Dockerfile paths to the checkout, forbid secrets in build arguments, validate
  workflow/registry ownership, and route completed artifacts through a normal
  application revision and Plan.
- Protect `main` with required CI/DCO checks. Make release jobs consume evidence
  from the tested commit, add Landing CI, pin third-party Actions by digest, and
  publish multi-architecture SBOM/provenance-bearing artifacts.
- Publish a signed, versioned compatibility manifest for Core, UI, CLI, agent,
  and charts. Require cross-repository contract, upgrade, install, and smoke
  tests, then promote or roll back the manifest and matching artifacts as one
  coherent release set.

### Month 1 exit gate

- Three named design partners have isolated workspaces and complete onboarding.
- An agent disconnect/reconnect and token revocation are demonstrated safely.
- Workspace escape, secret exposure, and unauthorized mutation tests pass.
- No terminal WebSocket URL contains a bearer JWT; ticket expiry and replay
  tests pass, or terminal/exec remains unavailable in Cloud.
- OpenCost data is traceable to its source query.
- AI can explain a real failed workload but cannot mutate it.
- Fresh install and first cluster connection pass on AMD64 and ARM64.
- A manually registered immutable image digest is traceable through Artifact,
  application revision, Plan, and audit records without using the source builder.
- The Cloud preview is deployed from one compatibility manifest, and a failed
  cross-repository smoke test prevents promotion and exercises set rollback.

## Month 2: Living Canvas And Real Integrations

**Dates:** September 12-October 11, 2026

**Outcome:** KubeOrch reconstructs an application from a cluster and makes live
state, routing, delivery, metrics, and cost visible on the graph.

### Topology and auto-linking

- Build a relationship engine using labels/selectors, owner references,
  references in specs, and optional observed traffic.
- Collapse ReplicaSets and Pods under actual controller/delivery ownership.
  Keep EndpointSlices and PersistentVolumes inspectable as resolved children
  without implying application ownership.
- Auto-link these declared/resolved relationships:
  - Gateway/HTTPRoute/Ingress -> Service -> EndpointSlice -> endpoint target.
    Resolve each slice using `addressType`, addresses, conditions, and optional
    `targetRef`; Pod -> workload is one variant alongside VM/external/unresolved
    endpoints.
  - ConfigMap/Secret/ExternalSecret -> consuming workload and key reference.
  - Workload -> PVC -> PV -> StorageClass and snapshots, using PVC
    `spec.volumeName`, PV `spec.claimRef`, and reclaim policy rather than
    `ownerReferences`.
  - HPA/KEDA/PDB/NetworkPolicy -> selected workload.
  - ServiceAccount -> RoleBinding/Role and affected workload.
  - Argo CD/Flux object -> Git revision -> managed resources.
- Classify every edge as **declared**, **resolved**, **observed**, **broken**, or
  **blocked**. Never imply traffic from a hand-drawn line alone.

### Live canvas

- Put health, rollout phase, readiness, restart count, drift, and last-observed
  time on each node.
- Put endpoint readiness and route resolution on edges.
- Add an attention layer for failed rollouts, missing backends, denied routes,
  pending claims, missing secret references, and stale agents.
- Add a time cursor to compare the graph before and after a release.
- Keep the canvas readable through application grouping, collapsed generated
  children, filters, and a details panel rather than one tile per API object.

### End-to-end adapters

- **Prometheus:** configure/discover a data source, authenticate, query instant
  and range APIs, map series to nodes/edges, show freshness, and test against a
  disposable Prometheus instance.
- **Argo CD:** discover/connect, map Applications to KubeOrch applications, show
  sync/health/revision/conditions, observe reconciliation, and deep-link to the
  owning Application.
- **Flux:** observe GitRepository, Kustomization, and HelmRelease source,
  revision, readiness, and reconciliation.
- **OpenCost:** move the Month 1 preview onto the common integration contract.
- **GitHub Actions preview:** publish a versioned Action that exchanges GitHub
  OIDC for a short-lived scoped credential, registers the tested commit and
  immutable image digest/evidence, and receives Plan/release status. It does not
  bypass approval or deploy directly. Before exchange, validate the configured
  issuer and audience, subject, repository ID/name, ref, workflow identity and
  `job_workflow_ref`, environment, and `iat`/`nbf`/`exp` time bounds against the
  workspace trust policy.
- Replace the false global health label with actual dependency and integration
  health.

### Month 2 exit gate

- Against a versioned fixture corpus and documented supported-relationship
  denominator, live import reports precision and recall separately and reaches
  at least 90% recall and 98% precision without manual linking. At least 95% of
  watch-observed relationship changes appear on the canvas within 10 seconds;
  polled external integrations publish their separate freshness SLO.
- A broken Service selector and route backend are visible on the canvas within
  the freshness SLO.
- Argo CD and Prometheus pass automated install/connect/discover/query/map
  tests, not mocked UI tests.
- A disposable GitHub Actions fixture registers a digest-bound artifact and
  receives correlated KubeOrch status without a long-lived platform token.
- Every displayed status includes source and observation time.

## Month 3: Production Application Authoring

**Dates:** October 12-November 11, 2026

**Outcome:** A user can draft without cluster access, cover the production
resource relationships most applications need, and review a safe plan.

### Import, authoring, and planning

- Support Kubernetes multi-document YAML, Helm render/chart values, Kustomize,
  Docker Compose, Git repository, and live namespace import.
- Keep canvas, form, and YAML views on a round-trip-safe source model that
  preserves unknown fields and CRDs.
- Add server-side dry-run, schema validation, reference validation,
  immutable-field detection, policy results, route/backend checks, storage and
  secret-reference checks, and rollout impact.
- Show desired-to-Git and desired-to-live diffs before deploy.
- Add liveness/readiness/startup probes, security contexts, init containers,
  sidecars, affinity, topology spread, tolerations, and disruption guidance to
  workload authoring.

### Routing and networking

- Add Gateway API `Gateway`, `HTTPRoute`, `GRPCRoute`, and `ReferenceGrant`
  authoring/discovery, while retaining Ingress compatibility.
- Model host/path/header matches, TLS, backend weights, canary/blue-green
  traffic splits, route conditions, and controller ownership.
- Add `EndpointSlice`-based backend readiness and dual-stack awareness.
- Add optional observed-flow overlays through Cilium Hubble; do not infer
  runtime traffic from Kubernetes configuration alone.
- Explain NetworkPolicy reachability as intended policy first; show observed
  allowed/dropped flows only when a capable data source exists.

### Storage, secrets, identity, and policy

- Complete PVC inventory and link PVC/PV/StorageClass/CSI driver status.
- Add resize validation, access-mode compatibility, reclaim-policy warnings,
  and `VolumeSnapshot`/`VolumeSnapshotClass` discovery and actions.
- Replace plaintext Secret authoring as the recommended path with references to
  External Secrets Operator, Sealed Secrets, Vault, or an existing Secret.
- Never store or publish secret values in a workflow, blueprint, log, diff, or
  AI context.
- Add ServiceAccount, Role, RoleBinding, PodDisruptionBudget, ResourceQuota,
  LimitRange, and Certificate/Issuer relationships.
- Add VPA and KEDA discovery; keep them advanced authoring options until their
  integration tests pass.

### Month 3 exit gate

- A draft can be created and validated without a cluster, then planned against
  two environments.
- Gateway route, service backend, workload, policy, secret reference, and
  storage relationships round-trip through canvas and YAML.
- The plan blocks a missing secret, invalid backend, incompatible storage
  change, or denied policy before apply.
- No generated blueprint or export contains a secret value.

## Month 4: GitOps Delivery And Blueprint Library Alpha

**Dates:** November 12-December 11, 2026

**Outcome:** KubeOrch delivers reviewable changes and offers a curated,
Grafana-style library of reusable application infrastructure graphs.

### Delivery

- Add GitHub App and GitLab OAuth/App connections separate from login OAuth and
  container-registry credentials.
- Graduate the GitHub Action preview and publish a reusable workflow, GitLab CI
  component, and generic CI contract. Customer CI submits commit identity, test
  result, immutable image digest, SBOM/provenance/scan references, and environment
  to `/v1/api/`; KubeOrch returns Plan/release/deployment status.
- Authenticate CI with short-lived OIDC exchange where supported and scoped,
  rotatable tokens otherwise. Each provider adapter defines trusted issuer,
  audience, subject, repository, ref, workflow, environment, and token-time
  claims; GitHub reusable workflows also validate `job_workflow_ref`. Verify
  webhook signatures, replay protection, and artifact identity; never accept a
  mutable tag as the deployable result.
- Export deterministic YAML/Kustomize layouts and open a pull request with the
  plan, policy, cost estimate, and generated artifacts.
- Observe the Argo CD/Flux reconciliation back to the initiating release.
- Add approval-required direct apply for environments that intentionally do not
  use GitOps.
- Expose the same application/plan/apply/status/diff/log operations through the
  CLI with table, JSON, and YAML output.

KubeOrch does not become a general-purpose CI engine. GitHub Actions, GitLab CI,
Jenkins, Tekton, and other customer systems remain responsible for source
checkout, tests, builds, and scans. KubeOrch correlates their evidence with the
canvas and governs delivery. The built-in source builder is an optional managed
onboarding service only after the following minimum architecture exists:

- API persists an immutable job; separate workers atomically claim a lease,
  heartbeat, renew, recover abandoned work, and finish idempotently.
- Workspace quotas, bounded concurrency, fair scheduling, cancellation,
  retry/backoff, dead-letter handling, deduplication, and queue/run SLO metrics.
- Define an atomic job state machine whose terminal states are immutable.
  Cancellation wins over late worker failure/completion, revokes the lease, and
  remains `cancelled` across worker or API restart. Test cancel-then-fail,
  cancel-after-restart, and duplicate completion.
- Ephemeral rootless BuildKit workers with per-build filesystem, network,
  compute, disk, credential, and cache isolation; no Docker socket in Core.
- Persist normalized repository identity, requested ref, and resolved commit SHA
  in the immutable job before execution. Require that identity to match build
  evidence before creating an Artifact or application revision.
- Use commit-SHA-pinned input, checkout-confined paths, secret references rather
  than build arguments, controlled egress, log redaction/retention, SBOM,
  provenance, signing, scanning, and immutable digest output.
- Build completion creates an artifact event and proposed application revision;
  it never mutates a workflow or deploys outside the normal Plan path.

### Public Blueprint Library alpha

Use **Blueprint** for a reusable application graph; reserve **Component** for a
single resource editor and **Extension** for an installed API/operator adapter.

A blueprint revision contains:

- Immutable semantic version and content digest.
- Application graph plus generated manifests/overlays.
- Typed parameters, defaults, validation, and environment mappings.
- Required Kubernetes/API versions, integrations, CRDs, permissions, and
  cluster capabilities.
- Secret references but never secret values.
- License, source repository, publisher identity, changelog, provenance,
  signatures, scan/policy results, and automated example tests.
- Documentation, architecture preview, expected cost assumptions, and upgrade
  notes.

Users can import by library ID/URL, version, OCI reference, or local file. Import
always opens a preview where the user maps parameters, secret providers,
domains, storage classes, and environments before the blueprint becomes an
application draft.

Alpha scope:

- Ten tested official blueprints covering web API, worker, scheduled job,
  stateful service, and three-tier patterns.
- Search, categories, compatibility filters, version history, stars, installs,
  report/flag, and publisher pages.
- OCI-backed artifacts with signed immutable releases.
- A CLI publish/validate flow from Git; no arbitrary executable hooks.

### Month 4 exit gate

- A client imports a blueprint by ID, reviews it offline, maps secrets and
  storage, opens a PR, and watches Argo CD/Flux reach healthy state.
- A GitHub Actions and GitLab CI fixture each hand an attested image digest to
  KubeOrch and receive correlated Plan, release, and GitOps rollout status.
- If managed builds are enabled, restart, duplicate delivery, lease expiry,
  cancellation, quota, path traversal, malicious Dockerfile, secret-redaction,
  and cross-workspace isolation tests pass. Otherwise the feature remains off in
  Cloud and clearly experimental in Community.
- Every official blueprint passes Kind compatibility, policy, manifest,
  round-trip, and secret-leak tests.
- A blueprint cannot silently add permissions or change an immutable version.

## Month 5: AI Operations, Community Publishing, And Enterprise Depth

**Dates:** December 12, 2026-January 11, 2027

**Outcome:** AI proposes governed fixes, community publishers contribute safe
blueprints, and enterprise controls support production pilots.

### AI and operations

- Add **Draft from intent**, **Explain**, **Diagnose**, and **Propose fix** over
  the selected graph context.
- Proposed changes create a normal Plan with diff, validation, cost impact,
  policy, required approval, and rollback; AI never owns a separate apply path.
- Add scoped MCP tools for import, plan, validate, approval request, approved
  apply, rollout, logs, diagnostics, and cost.
- Before MCP exposes approved apply, implement protected-resource metadata and
  authorization-server discovery, strict metadata and RFC 9207 authorization
  response issuer validation, OAuth resource indicators, audience validation,
  and authorization-server-bound credential isolation. Use Client ID Metadata
  Documents for public clients and pre-registration for managed first-party
  clients; do not depend on dynamic client registration. Add cumulative-scope
  step-up for `insufficient_scope`, least-privilege scopes, secure token
  storage/rotation, and confused-deputy tests.
- Red-team prompt injection from logs/manifests, cross-workspace retrieval,
  token leakage, confused-deputy actions, and destructive tool requests.
- Add Loki or an OpenTelemetry-compatible log adapter for cross-pod search and
  retention. Direct Pod streaming remains a fallback only after active stream
  identity includes resource, container, and request options, with tests proving
  differently dimensioned subscribers stay isolated.

### Community blueprint publishing

- Open publishing with verified repository/domain ownership and maintainer
  identities.
- Add automated schema, render, compatibility, signature, license, image,
  vulnerability, secret, and policy checks.
- Add moderation queue, abuse reporting, takedown, deprecation, vulnerable
  version warnings, publisher trust levels, and reproducible build evidence.
- Support private workspace catalogs using the same artifact format and API.

### Enterprise depth

- Add SAML/OIDC provider management, groups, custom roles, environment approval
  policies, change windows, freeze controls, and separation of author,
  approver, and deployer.
- Export append-only audit events to webhook/object storage/SIEM targets.
- Add secret-manager-backed integration credentials, configurable retention,
  agent upgrade rings, break-glass flow, and restore drills.

### Month 5 exit gate

- Every AI mutation is authorized, planned, approved, and audited.
- A malicious blueprint and prompt-injected log fixture are rejected or safely
  contained.
- A production pilot enforces separation of duties and exports complete audit
  evidence.
- Cross-pod logs link back to the correct canvas component and release.

## Month 6: Production Beta And Proof

**Dates:** January 12-31, 2027

**Outcome:** The product is stable enough for a named production beta and has
evidence for what it claims.

- Freeze broad features and close reliability, security, performance,
  accessibility, upgrade, backup, and documentation gaps.
- Validate the supported Kubernetes version and provider matrix with managed
  clusters plus Kind/K3d.
- Test agent loss, control-plane loss, integration expiry, API throttling,
  partial rollout, Git conflict, OpenCost/Prometheus outage, and rollback.
- Add SBOM, signed images/artifacts, provenance, image and dependency scanning,
  secret scanning, pinned CI actions, and release smoke tests.
- Make the application workspace responsive and keyboard accessible; add visual
  regression tests for empty, loading, stale, degraded, permission-denied,
  long-content, and large-graph states.
- Publish an evidence-backed Community/Cloud/Enterprise feature matrix and
  replace placeholder pricing with a design-partner offer based on measured
  hosting and support cost.
- Publish migration guidance for deprecated Ingress usage toward Gateway API.

### Six-month exit gate

- At least three design partners have used KubeOrch weekly for eight weeks and
  at least one runs a governed production pilot.
- The north-star import/design/plan/deliver/observe/recover flow succeeds on the
  supported matrix.
- At least 90% of supported application relationships auto-link in fixtures;
  the versioned corpus also maintains at least 98% precision and the documented
  freshness SLO; unresolved edges explain why.
- Argo CD, Flux, Prometheus, OpenCost, GitHub/GitLab, notifications, registries,
  and the agent have automated contract and end-to-end tests.
- CI artifact handoff is digest-bound and traceable from provider run through
  Plan, Git commit/apply operation, reconciliation, and canvas state.
- Approved MCP apply passes protected-resource discovery, resource-indicator,
  issuer, audience, credential-isolation, registration, cumulative scope
  step-up, token-handling, and confused-deputy tests.
- Release gates follow `RELEASE_PROCESS.md`. Any accepted critical/high-severity
  security exception is current, explicitly approved, time-bounded, owned,
  supported by evidence, and guarded by documented compensating controls.
- Every status and marketing claim links to an observable product path and a
  release test.

## Resource Coverage Policy

KubeOrch will not make every Kubernetes object a top-level canvas node.

| Treatment | Resource examples | Six-month timing |
| --- | --- | --- |
| First-class authored nodes/relationships | Deployment, StatefulSet, DaemonSet, Job, CronJob, Service, Gateway/HTTPRoute, Ingress, ConfigMap, secret reference, PVC, HPA, NetworkPolicy, PDB | Existing plus Months 2-3 |
| Application policy and identity context | ServiceAccount, Role/RoleBinding, ResourceQuota, LimitRange, Certificate/Issuer, ExternalSecret, KEDA, VPA | Months 3-5 |
| Observed/collapsed children | ReplicaSet, Pod, EndpointSlice, Event, PV, StorageClass, VolumeSnapshot, controller conditions | Month 2 onward |
| Extension-defined resources | Argo CD, Flux, operators, service mesh, databases, backup, policy engines | Only after discovery/schema/health tests pass |
| Cluster administration | Node, Namespace, ClusterRole, CRDs, CSI/CNI/controller inventory | Operational views, not default application nodes |

Unknown CRDs must round-trip safely and render generically from the cluster's
served OpenAPI schema. Hand-maintained forms may enhance high-value extensions,
but must not invent `apiVersion`, kind, or spec structure.

## Canvas Innovation Backlog

These ideas are prioritized because they build on KubeOrch's existing graph and
live-status foundation:

1. **Topology truth layers** - toggle desired, Git, live, and observed traffic;
   highlight disagreement rather than merging it invisibly.
2. **Edge health** - show route acceptance, ready endpoints, traffic rate,
   latency/error rate, policy decision, and last sample on the relationship.
3. **Release time travel** - scrub across releases and incidents to see graph,
   status, traffic, cost, and configuration change together.
4. **Blast-radius preview** - show which routes, workloads, policies, secrets,
   storage, and consumers a proposed change can affect.
5. **Intent checks** - explain broken selectors, unresolved references, missing
   probes/PDBs, unsafe storage changes, unbounded resources, and exposed routes.
6. **Cost-aware graph** - aggregate OpenCost at each component and edge group,
   compare environments/releases, and explain the largest change.
7. **Evidence-backed AI** - every explanation cites the exact resource, event,
   metric window, log lines, Git revision, or policy result it used.
8. **One-click incident bundle** - create a redacted, time-bounded package of
   topology, diff, events, metrics, logs, and costs for support or postmortems.

Observed traffic should come from a real source such as Cilium Hubble or
OpenTelemetry. Prometheus supplies time-series overlays. Kubernetes
EndpointSlices supply resolved backend readiness. These signals must not be
conflated.

## Immediate Four-Week Backlog Order

1. Fix packaging, API URL/ports, ARM64 artifacts, dependency risk, and false
   product claims.
2. Define workspace-scoped domain contracts and migrate authorization checks.
3. Add PAT/service-account scopes and append-only audit events.
4. Package the Observe-mode outbound agent with mTLS and generated RBAC.
5. Encrypt/redact notification credentials and repair registry authentication
   tests.
6. Build the integration contract and disposable test harness.
7. Ship OpenCost detection/query/mapping and the first cost canvas overlay.
8. Publish the open skill and read-only MCP/AI Diagnose path.
9. Onboard three design partners manually and record every point of friction.
10. Start the relationship engine with owner references, selectors,
    EndpointSlices, routes, volumes, and secret references.

## Delivery Rules

- No more than three active product bets at once: client trust, living canvas,
  and one release-specific capability.
- A monthly outcome can ship incrementally behind workspace feature flags, but
  its exit gate is not waived.
- Each integration has an owner, compatibility matrix, test fixture, credential
  threat model, and removal/deprecation path.
- Every mutating API is idempotent or uses an operation ID and exposes progress.
- Marketing, docs, and pricing are updated in the same release as behavior.
- Client feedback changes priority inside the six-month boundary; it does not
  justify skipping tenant isolation, audit, secrets, or deployment safety.

## Measures Of Progress

- Time from invite to connected cluster and first reconstructed application.
- Percentage of graph relationships auto-linked and percentage unresolved with
  an actionable explanation.
- Time from failed rollout to identified cause and approved remediation.
- Deployment success, rollback, and Git reconciliation rates.
- Percentage of applications with fresh health, delivery, logs, and cost data.
- Integration connection success and stale/error duration by adapter.
- AI proposal acceptance, rejection, validation failure, and unsafe-action block
  rates.
- Blueprint import-to-success rate, upgrade success, and security rejection rate.
- Weekly active applications/workspaces and design-partner retention.
- Critical/high vulnerability and production incident remediation time.

## Decisions To Make With Design Partners

- Which roles and approval split are necessary for the first paid pilot?
- Which namespaces/resources may the agent observe, and what data may leave the
  cluster for logs, diagnostics, cost, and AI?
- Is GitOps mandatory in production workspaces or configurable by environment?
- Which managed Kubernetes providers and minor versions are contractual?
- Which identity provider and audit export target matter first?
- Is Prometheus plus Hubble the first traffic source, or must a service mesh be
  supported first?
- Which ten official blueprints represent real client workloads?
- What support response and deployment model will the first clients pay for?

Review this roadmap weekly during the six-month push. Work that does not advance
a current monthly exit gate or a named design-partner requirement is deferred.
