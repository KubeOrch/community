# KubeOrch Product Audit

> Audited: August 11, 2026
>
> Scope: `core`, `ui`, `cli`, `landing`, `docs`, `community`, and `.github`

This document is a point-in-time assessment of what KubeOrch is, what is
implemented, and what must be corrected before expanding the product. It is the
evidence base for [ROADMAP.md](ROADMAP.md).

## Executive Assessment

KubeOrch is not an empty prototype. It has a meaningful backend and UI
foundation for visually designing and operating Kubernetes workloads. The main
problem is that the repositories do not yet form a reliable product:

- The self-hosted quickstart has unresolved image, port, and frontend API URL
  risks.
- The CLI is a local Docker Compose launcher, not a client for the KubeOrch API.
- The hosted product is a Clerk-backed waitlist, not a hosted KubeOrch service.
- Product claims are ahead of the implementation.
- The UI exposes many screens, but the primary workflow requires a live cluster
  before a user can draft a design.
- Security alerts, release smoke tests, and end-to-end cluster testing need to
  be treated as release blockers.
- Architecture and roadmap documents contradict the shipped system.

The right next move is consolidation, not feature count. KubeOrch should first
make one complete loop trustworthy: connect or import, design, validate, review
a diff, deploy, observe, and roll back.

## Repository Inventory

| Repository | What exists | Important gap |
| --- | --- | --- |
| `core` | Go/Gin API, MongoDB persistence, JWT and OAuth, workflow execution, cluster connections, Kubernetes resource watchers, SSE, pod logs, imports, image builds, alerts, notifications, metrics, registries, and CRD plugins | Limited automated coverage for the size of the operational surface; no hosted tenancy boundary, API tokens, GitOps adapter, OpenCost, AI, MCP, or audit log |
| `ui` | Next.js application with dashboard, cluster management, workflow canvas, 12 core resource editors, resources, pod logs, terminal, builds, imports, alerts, metrics, integrations, settings, and version comparison | A draft requires a cluster; runtime configuration is fragile; mobile header collision; misleading global health state; no AI or cost experience; large dependency and lint debt |
| `cli` | Cross-platform Go CLI for local initialization and Docker Compose service management (`init`, `start`, `stop`, `restart`, `logs`, `status`, `exec`, `debug`) | No backend login, API token, cluster/workflow/resource commands, plan/apply, remote logs, cost commands, self-update, `clean`, or MCP server |
| `landing` | Marketing site, Clerk sign-up, hosted waitlist, newsletter, pricing presentation | Hosted dashboard is not implemented and several claims do not match current behavior |
| `docs` | Buildable Starlight site with architecture, API, CLI, deployment, and troubleshooting content | Port, route, deployment, and product-capability statements conflict across pages and with the shipped Compose/Docker configuration |
| `community` | Governance, roadmap, API stability, release process, contributor ladder, and architecture proposals | Roadmap sequencing is feature-led and stale; the accepted single-image production decision was not implemented |
| `.github` | Organization health, governance, security, DCO, branch-protection, and CNCF preparation documents | Several public claims describe future capabilities as current capabilities |

## Implemented Product Foundation

### Core platform

The backend already contains the difficult beginnings of a useful platform:

- Workflow CRUD, save, run, history, compare, restore, status streaming, and
  node diagnostics.
- Kubernetes connections through kubeconfig, bearer token, client certificate,
  service account, and OIDC methods, with encrypted stored credentials.
- Resource inventory, status watches, synchronization, pod lookup, pod log
  streaming, and an interactive terminal.
- Docker Compose and Git repository import sessions.
- Source-to-image build jobs and registry integrations.
- Alert rules, alert events, notification channels, user notifications, and
  cluster/resource metrics.
- A seeded CRD extension catalog and 12 built-in Kubernetes resource templates:
  Deployment, StatefulSet, Service, Ingress, ConfigMap, Secret, PVC, Job,
  CronJob, DaemonSet, HPA, and NetworkPolicy.

The extension catalog is not equivalent to 57 working third-party integrations.
See [INTEGRATION_AUDIT_2026-08.md](INTEGRATION_AUDIT_2026-08.md) for the
end-to-end maturity audit.

These are foundations. They are not yet proof that every flow is safe across
supported Kubernetes versions or production deployment modes.

### Logs

Pod logs are implemented end to end for a single Pod resource. Core retrieves a
historical tail, follows new lines from the Kubernetes API, and sends them over
SSE. The UI reconnects, downloads logs, and caps the browser buffer at 5,000
lines.

The feature does not yet satisfy the landing-page claim. It lacks container
selection, search, severity and time filtering, cross-pod aggregation,
persistent history, and a scalable log-store integration. The server also keys
an active stream by resource ID, so different subscribers cannot reliably ask
for different containers or stream options.

### Automated verification observed during this audit

- `cli`: all Go tests passed.
- `core`: all Go tests passed after dependency resolution; the suite took about
  92 seconds on this machine.
- `ui`: TypeScript passed; 82 tests passed across 7 files.
- `ui`: lint failed with 32,216 Prettier errors across 175 files, dominated by
  CRLF/LF configuration mismatch, plus TypeScript and hooks warnings.
- `landing`: typecheck and production build passed; lint failed with 6 errors
  and 2 warnings in visual-effect components.
- `docs`: production build passed and indexed 25 documentation pages.

No full browser-to-cluster test, Kubernetes compatibility matrix, upgrade test,
or published-image smoke test was found.

### CI, delivery, and build execution

KubeOrch's repository CI and its customer-facing delivery product are separate
surfaces today:

- Core runs lint, race-enabled tests, coverage, and build checks on pull requests
  and `main`; UI runs lint, typecheck, tests, and build on pull requests; CLI
  runs lint plus Linux/Windows tests and builds. Docs builds on pull requests.
- Tag-triggered Core and UI release workflows build AMD64 images and publish
  them independently of the pull-request CI jobs. They disable provenance. CLI
  security and integration-test steps are non-blocking, many Actions use mutable
  version tags, and the audited Core, UI, and CLI `main` branches have no GitHub
  branch protection.
- Landing has no repository workflow. There is no cross-repository release
  manifest, compatibility gate, upgrade test, signed provenance chain, or
  atomic promotion of matching Core, UI, and CLI versions.
- The product has no GitHub/GitLab App, reusable Action/CI component, signed
  webhook receiver, pipeline/run model, commit/deployment status, artifact
  attestation handoff, or delivery correlation. Argo CD and Flux remain static
  catalog forms rather than delivery integrations.

The built-in source-to-image feature is not a production queue. Each API request
creates a MongoDB record labelled `pending` and immediately launches an
unbounded goroutine in the Core process. Work executes `git`, Nixpacks, and
`docker build/login/push` against the Core host and its shared Docker daemon.
There is no durable claim/lease, worker capacity, fair scheduling, retry policy,
heartbeat, restart recovery, deduplication, cross-replica coordination, retained
log store, queue metrics, or build-specific automated test.

The current path also has release-blocking security and integrity issues:

- Repository Dockerfiles execute with access to the Core host's builder. Builds
  are not isolated by workspace, filesystem, network, CPU, memory, disk, or
  runtime identity.
- `buildContext` and `dockerfile` paths are joined without proving their resolved
  paths remain inside the checkout.
- Build arguments are persisted and returned as ordinary fields, so they cannot
  be treated as secret inputs.
- Registry lookup is global by ID, the GitHub clone path can reuse the first
  globally configured GHCR token, and the linked workflow ID is not validated
  for ownership when the build is submitted.
- A successful build directly rewrites Deployment images in the linked workflow
  rather than creating a normal application revision and Plan.
- Cancellation is held in an in-memory map. A different Core replica can mark a
  build cancelled without stopping the process, and a restart leaves active
  records with no recovery owner. The cancelled process can subsequently enter
  the normal failure handler and overwrite the terminal state as failed.
- The resolved commit SHA is printed to the transient SSE stream but is not
  persisted into the build record, so the resulting image lacks a durable source
  identity link.

KubeOrch should therefore be integration-first: customer CI builds and tests,
then reports a commit, immutable image digest, provenance, SBOM, and scan result
to the Platform API. KubeOrch creates a governed application revision/Plan and
delivers through GitOps or approved direct apply. An optional managed build
service may remain for zero-configuration onboarding, but it must be an isolated
worker service behind a durable queue, not part of the Core API process.

## Product Truth Gaps

The landing site currently claims or illustrates capabilities that are absent,
partial, or use invalid CLI syntax:

- "150+ service templates" - the backend has 12 core resource templates and a
  large CRD/operator catalog, not 150 production-ready application templates.
- "Auto-wiring" and automatic service discovery - planned, not implemented as
  an end-to-end product workflow.
- One-click Prometheus, Grafana, and Loki stacks - illustrated, not delivered as
  curated, tested stacks.
- Existing Kubernetes manifest import - the implemented import path is centered
  on Docker Compose and Git repositories containing Compose input.
- `orchcli init my-cluster` - `init` does not accept that positional workflow.
- `orchcli start --watch` - `start` has no `--watch` flag.
- Filter logs by service, severity, or time - not implemented in the UI.
- Pro managed hosting and Enterprise AI capabilities - both are waitlist/future
  offerings, not currently purchasable services.
- Testimonials and "thousands of teams" language are not supported by the
  empty adopters list or an evidenced customer program.

Until the corresponding exit criteria pass, the site should label these items
as roadmap capabilities or remove them.

## Reliability And Security Findings

### Self-hosted runtime

- The UI Dockerfile runs on port 3000, while the production Compose file maps
  port 3001 to port 3001.
- `NEXT_PUBLIC_API_URL` is consumed in browser code and therefore needs a build-
  time or same-origin runtime strategy. Supplying it only as a runtime container
  environment variable is not a dependable Next.js public configuration path.
- With no configured API URL, UI requests such as `/auth/methods` are sent to
  the UI server and return 404.
- The reported macOS/ARM64 quickstart failure remains open; multi-architecture
  image publication and a real release smoke test must prove the fix.
- Documentation refers to multiple incompatible port and deployment models.

### Dependency state

GitHub reported 25 open Dependabot alerts in `core` (7 critical, 6 high) and 118
in `ui` (48 high). A current lockfile audit reported:

- `ui`: 16 vulnerable packages (12 high, 4 moderate), including direct
  dependencies `next`, `axios`, `js-yaml`, and `uuid`.
- `landing`: 31 vulnerable packages (2 critical, 18 high), including direct
  dependencies in Clerk, Next.js, Resend, Wrangler, and PostCSS paths.
- `docs`: 14 vulnerable packages (11 high), including Astro and Sharp paths.

Most findings report patched versions. Remediation still needs regression tests
and must be completed before a public production release.

### Access and tenancy

- The current user model has admin/user roles and invite settings, but no
  workspace or organization data boundary suitable for a hosted multi-tenant
  service.
- There is no personal access token or scoped API-key lifecycle.
- Cluster credentials are stored by the central backend. A hosted product
  should prefer an outbound, least-privilege cluster agent so customer API
  servers do not need to be exposed and long-lived kubeconfigs do not need to be
  stored in the SaaS control plane.
- The terminal WebSocket places a JWT in the URL. Replace it with a short-lived,
  audience-bound session ticket.
- There is no immutable audit event stream for administrative, deployment, or
  AI-initiated actions.

## UI And Workflow Findings

The interface has useful building blocks and is more coherent than a throwaway
prototype, but it needs product-level information architecture.

- A user must connect a live cluster before creating a workflow. Drafting,
  importing, and validating should be possible without production access;
  cluster selection belongs at plan/deploy time.
- The dashboard is card-heavy and emphasizes counts before it helps a user
  answer "what needs attention?" or continue recent work.
- The navigation mixes product concepts (workflow designer), infrastructure
  inventory (resources/clusters), and capabilities (monitoring/integrations)
  without an application-centric hierarchy.
- Mobile at 390px has a sidebar-toggle/search collision and inefficient vertical
  density.
- "All systems operational" is displayed while backend requests fail and no
  cluster is connected.
- Backend failures produce duplicate generic 404 toasts instead of one durable,
  actionable connection state.
- The visual system uses many isolated cards and status colors; future design
  work should reduce decoration and make application state, desired/live drift,
  risk, and next actions the hierarchy.

Final visual direction, palette, typography, and layout remain a product-owner
decision. The roadmap defines functional UX outcomes without choosing those
visual details.

## Architecture Contradictions To Resolve

1. The accepted 2025 architecture calls for one monolithic production image,
   while the shipped CLI uses separate Core, UI, and MongoDB containers.
2. The roadmap calls the CLI a future API client, while CLI documentation still
   frames source-repository orchestration as its primary job.
3. The product is marketed as "no-code" and "zero YAML," while the durable
   enterprise value is more likely visual authoring with inspectable, exportable
   Kubernetes and GitOps artifacts.
4. The roadmap proposes building CI and deployment machinery that Argo CD, Flux,
   and existing CI systems already provide. KubeOrch should integrate with those
   systems rather than become another CD controller.
5. The plugin catalog is described as application templates, CRD plugins, and
   one-click stacks in different places. These need separate domain models and
   user language.
6. The product labels an in-process goroutine launcher as a build queue and then
   mutates workflow state on completion. Build execution must either remain in
   customer CI or move to isolated workers whose result enters the same
   revision, Plan, approval, and audit path as every other change.

## External Landscape Signals

- Kubernetes retired Ingress NGINX in March 2026 and recommends migration to
  Gateway API or another maintained controller. Gateway API support should move
  ahead of more Ingress-specific work:
  <https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/>
- Argo CD and Flux already provide Git-backed reconciliation, drift handling,
  and deployment automation. KubeOrch should produce and review Git changes,
  then observe these controllers:
  <https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/>
  <https://fluxcd.io/flux/guides/image-update/>
- OpenCost exposes allocation, asset, and cloud-cost APIs and now includes its
  own MCP server. KubeOrch should consume these interfaces, not build a cost
  engine:
  <https://opencost.io/docs/integrations/api/>
  <https://opencost.io/docs/integrations/mcp/>
- GitHub reusable workflows can use OIDC claims to standardize deployment
  integrations without distributing long-lived cloud credentials. KubeOrch
  should use the same short-lived trust pattern for CI artifact registration:
  <https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-with-reusable-workflows>
- BuildKit supports remote/Kubernetes builders, rootless workers, bounded
  parallelism and disk garbage-collection limits, plus SBOM/provenance
  attestations. These are minimum building blocks for an optional managed build
  service, not a reason to execute Dockerfiles inside Core:
  <https://docs.docker.com/build/builders/>
  <https://docs.docker.com/engine/security/rootless/>
  <https://docs.docker.com/build/buildkit/configure/>
  <https://docs.docker.com/build/metadata/attestations/>
- Kubernetes UI competitors are becoming application-centric and context-aware.
  Headlamp places AI and MCP tools next to the current workload and gates write
  operations; Monokle keeps visual/form editing tied to generated YAML and Git:
  <https://headlamp.dev/docs/latest/learn/mcp-support/>
  <https://docs.monokle.io/>
- The July 2026 MCP authorization specification requires protected-resource and
  authorization-server discovery, resource/audience binding, authorization
  response issuer validation, authorization-server credential isolation,
  defined client registration, least-privilege cumulative scope step-up, and
  secure token handling. A static API key alone is not sufficient for the
  hosted MCP path:
  <https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization>

## Conclusion

KubeOrch has enough implemented surface to justify continued investment, but it
does not need another broad feature phase yet. It needs a trusted product loop,
honest positioning, a supported deployment model, and an API-first architecture
that the UI, CLI, hosted service, integrations, and AI tools all share.
