# KubeOrch at Point Blank Winter of Code 2026

> **Status: participating.** KubeOrch is one of the
> [selected projects](https://www.pointblank.club/woc/projects) for
> [Point Blank Winter of Code 2026](https://pointblank.club/woc) (PBWoC). The contribution
> window is open until **14 January**.

PBWoC runs the program end to end: contributor registration, applications, and the official
timeline all live on [pointblank.club/woc](https://pointblank.club/woc). This folder only
describes KubeOrch's side: the project ideas and how we'd like contributors to work with us.

- **[Project ideas](ideas.md)**: the Option A and B projects in detail
- **[Contributing guide](https://github.com/KubeOrch/.github/blob/main/CONTRIBUTING.md)**: setup, claiming issues, PR process
- **[AI usage policy](https://github.com/KubeOrch/.github/blob/main/AI_POLICY.md)**: applies to every contribution

## Key dates

| Dates | What happens |
|---|---|
| 14 Dec to 14 Jan | Contribution window |
| 15 to 21 Jan | Maintainers choose their contributors |
| 23 Jan | Selected contributors are announced |
| 23 Jan to 24 Feb | Coding period |
| 8 to 14 Mar | Maintainers nominate their best contributors |

If these ever differ from [pointblank.club/woc](https://pointblank.club/woc), go by the PBWoC site.

## What is KubeOrch?

KubeOrch is an open-source (Apache-2.0), canvas-first workspace for
designing, validating, and operating applications on Kubernetes. You draw
your application (workloads, services, ingress, config, storage) on a canvas,
KubeOrch generates and validates the Kubernetes manifests, and it shows the
live state, cost, and health of the application in the same place.

| Repo | Stack |
|---|---|
| [core](https://github.com/KubeOrch/core) | Go 1.25, Gin, MongoDB |
| [ui](https://github.com/KubeOrch/ui) | Next.js, React, TypeScript, ReactFlow |
| [cli](https://github.com/KubeOrch/cli) | Go, Cobra |
| [docs](https://github.com/KubeOrch/docs) | Astro, Starlight |

All PBWoC work is on the open-source **Community edition**. Nothing built
during the program goes into a paid product tier.

## Three ways to contribute

### Option A: Build a feature inside KubeOrch

Take ownership of a module in KubeOrch itself, from design to merged PRs.
Each idea describes the problem and what done looks like; you plan how to get there.

| Project | Difficulty | Skills |
|---|---|---|
| [A1. Gateway API routing on the canvas](ideas.md#a1-gateway-api-routing-on-the-canvas) | Medium to hard | Go templates, Kubernetes Gateway API, React/ReactFlow |
| [A2. Application intent checks](ideas.md#a2-application-intent-checks) | Medium to hard | Go, Kubernetes object model, testing, some React |

### Option B: Integrate an open-source project with KubeOrch

Connect a widely used open-source tool to KubeOrch so that people running
KubeOrch in production see more of their system in one place.

| Project | Difficulty | Skills |
|---|---|---|
| [B1. Prometheus metrics on the canvas](ideas.md#b1-prometheus-metrics-on-the-canvas) | Medium | Go (HTTP, JSON), PromQL basics, React |
| [B2. cert-manager TLS health on Ingress nodes](ideas.md#b2-cert-manager-tls-health-on-ingress-nodes) (alternate) | Medium | Go, Kubernetes API and CRDs, TLS basics, React |

B2 is an alternate project: it runs only if there is mentor capacity after B1.

### Option C: Pick individual issues

Prefer smaller, independent tasks across repositories? Work on issues
labelled **`pbwoc`**:

- [All `pbwoc` issues across KubeOrch](https://github.com/search?q=org%3AKubeOrch+label%3Apbwoc+state%3Aopen&type=issues)
- [`pbwoc` + `good first issue`](https://github.com/search?q=org%3AKubeOrch+label%3Apbwoc+label%3A%22good+first+issue%22+state%3Aopen&type=issues): start here if this is your first contribution

The `pbwoc` label only means "in scope for PBWoC contributors". It carries no
points, and nobody is ranked by how many labelled issues they close. Use
`good first issue` and `size/*` to judge difficulty.

## How we review contributions

Applications and selection happen through PBWoC. On our side, there is no
ranking or leaderboard: maintainers look at the work you did in KubeOrch
repositories during the contribution window. What we look for:

- You set up KubeOrch locally using the
  [contributing guide](https://github.com/KubeOrch/.github/blob/main/CONTRIBUTING.md#set-up-your-environment)
  (reporting a broken setup step is a great first issue).
- You understood the problem before writing code, and asked good questions.
- Your PRs are focused, tested, and you responded well to review.
- You can explain your own code. See the [AI policy](https://github.com/KubeOrch/.github/blob/main/AI_POLICY.md).
- For Option A or B: you've worked in the area of the project and have a
  realistic idea of how you'd approach it.

Quality matters far more than quantity. One well-done PR beats five rushed ones.

## Rules of the road

- Work on **one issue at a time** and finish it before taking another.
  Comment `/assign` to claim an issue and `/unassign` if you stop.
- You don't need to be assigned to explore. If someone else already has an
  open PR for the same issue, talk to them first.
- Discuss everything in public, on issues and PRs. Don't message maintainers
  privately unless they ask you to.
- Maintainers reply within **three working days**. Wait at least that long
  before following up.
- Write your comments in your own words.
- Follow the [Code of Conduct](https://github.com/KubeOrch/.github/blob/main/CODE_OF_CONDUCT.md)
  and the [PBWoC rules](https://pointblank.club/woc/rules). Where KubeOrch's
  rules are stricter, they apply.

## During the coding period

- **Kickoff call:** contributor and mentor agree on the plan and the PRs to
  deliver. That agreement is what the work is evaluated against.
- **Weekly:** a short written update on your project tracking issue (done, next,
  blocked). Mentors spend about 4 to 5 hours a week on reviews and calls.
- **End of program:** every contributor receives a few lines of honest
  written feedback, whether or not they are nominated.

## Questions

Comment on the issue you're working on, or open an issue in this repository
with the `question` label.
