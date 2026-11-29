# Structure for the upcoming DevOps learning guide

This is the preparation plan for organising the upcoming guide, not the guide itself. The current source catalog has **131 mini projects**; the full upload may change that count. The profile uses **130+** so it can grow without repeated cosmetic edits.

## One entry point, five tracks

Keep the profile short. Link to one guide index, which then links to projects and existing implementation repositories. A mini project does not need a new repository just to appear in the catalog.

| Track | Stable IDs | Current catalog | Scope |
| :--- | :--- | ---: | :--- |
| Foundations | `F-01` onward | 28 | Git, containers, CI/CD, Terraform and AWS foundations |
| Linux servers & EC2 | `VM-01` onward | 19 | Linux, networking, configuration and EC2 operations |
| Kubernetes & EKS | `K8S-01` onward | 56 | Workloads, clusters, networking, security and GitOps |
| Managed containers & serverless | `SL-01` onward | 5 | ECS, Fargate, Lambda and CloudFront |
| Operations | `OPS-01` onward | 23 | Observability, reliability, data protection and recovery |

Preserve these source IDs when new projects are added. Existing labs can have older catalog numbers: map them explicitly by title and evidence instead of renumbering them silently.

## Suggested layout in the guide's eventual home

```text
README.md                         Short introduction and track links
CATALOG.md                        Searchable project index and status
foundations/F-01-short-title/     One folder per independent exercise
linux-ec2/VM-01-short-title/
kubernetes-eks/K8S-01-short-title/
serverless/SL-01-short-title/
operations/OPS-01-short-title/
templates/project-readme.md       Shared format for future exercises
```

Decide the guide's home after reviewing the full upload. Reuse existing project repositories through links; avoid moving working code or copying the DevSecOps template into every lab. The full phased EKS template stays a separate resource for complete platform projects.

## A useful project index

Each row should contain **ID, title, track, environment, build status, proof status, cleanup status, and a link**. Use text labels so the information remains understandable without colours or icons.

- **Build:** Planned / In progress / Built.
- **Proof:** Pending / Passed / Failed, with dated evidence.
- **Cleanup:** Not created / Required / Verified / Retained intentionally, with a reason.
- **Environment:** Local / AWS / Either. Document billable resources and cleanup before deployment.

Do not infer completion from a README or a successful apply. Track build, proof and cleanup separately. A guide being published does not mean all its exercises have been completed.

## Consistent project README

1. **Learn:** one objective and the prerequisites.
2. **Build:** the smallest implementation, exact file locations and commands.
3. **Prove:** expected behaviour, a deliberate failure and recovery.
4. **Evidence:** captured output, dates, learner-reported results and pending checks clearly distinguished.
5. **Cleanup:** what to remove, what is retained, and verification.
6. **Lessons:** decisions, mistakes, troubleshooting and further reading.

Use absolute GitHub Markdown links. Keep credentials, state, saved plans, kubeconfig and local account details out of Git. Project tools belong in the development environment.

## Repository presentation

Use concise descriptions and a small number of accurate topics. Useful shared topics include `devops`, `learning-resources`, `hands-on-labs`, `aws`, `terraform`, `kubernetes`, `linux` and `sre`; apply only those that describe a repository's actual contents.

Suggested profile pins today:

1. `bastion` — software project.
2. `codex-k8s-projects` — practical implementation and evidence.
3. `devsecops-template` — complete platform learning path.
4. `git-promotion-ladder` — delivery workflow and gates.
5. `eks-https-tls-labs` — focused technical explanation.
6. `NixOS` — my version-controlled declarative workstation, built on Sly-Harvey's configuration.

When the full guide is published, give its index one of these six positions. Select that replacement based on the work you want visitors to see first.

## Design references

The [DevOps Exercises collection](https://github.com/bregman-arie/devops-exercises) is a reference for topic-first navigation across a large learning library. [onedr0p's profile](https://github.com/onedr0p) is a reference for using selected repositories as entry points to infrastructure work. The profile copy and banner in this repository are original.
