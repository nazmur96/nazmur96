# Structure of the DevOps learning library

The [131-project catalog](https://github.com/nazmur96/devops-sre-projects/blob/main/CATALOG.md) is now published in the existing learning repository. Three lab write-ups are available, one is in progress, and 127 implementations are coming soon. The [full guide](https://github.com/nazmur96/devops-sre-projects/blob/main/docs/PROJECT-GUIDE.md) preserves the uploaded Learn / Build / Prove objectives.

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

## Current layout

The learning repository is now named `devops-sre-projects`. Existing code folders and Terraform roots are preserved.

```text
README.md                         Short introduction and track links
CATALOG.md                        Generated 131-project index and status
docs/PROJECT-GUIDE.md             Full uploaded project guide
docs/CATALOG-NUMBERING.md         Current IDs mapped to historical numbers
docs/LEGACY-LAB-INDEX.md          Earlier checkpoints preserved
catalog/progress.json            Published lab links and dated evidence
scripts/generate-catalog.mjs     Generates the catalog from guide + progress
docs/01-…04-*/                   Existing lab write-ups; paths preserved
terraform/, kubernetes/, labs/   Existing implementations; paths preserved
```

The four existing labs now map to **F-14**, **F-20**, **F-21** and **K8S-16**. Historical text remains identifiable through current-ID notices and the numbering map. No Terraform root or backend path was moved.

Add new projects using stable IDs. Update the source guide and progress records, regenerate the catalog inside the development environment, and update the root README and profile counts when they change. The full phased EKS template remains a separate resource for complete platform projects.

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

Suggested profile pins:

1. `NixOS` — my version-controlled declarative workstation, built on Sly-Harvey's configuration.
2. `homelab` — management services, identity blueprints, access routing and recovery.
3. `workstation-architecture` — the workstation and homelab design guide.
4. `devops-sre-projects` — the 131-project catalog and published lab records.
5. `devsecops-template` — complete platform learning path.
6. `bastion` — software project.

These are recommendations, not a record of applied pins. GitHub's available API does not provide a profile-pin mutation; use **Customize your pins** on the profile. The three systems repositories are featured directly in the profile README.

## Design references

The [DevOps Exercises collection](https://github.com/bregman-arie/devops-exercises) is a reference for topic-first navigation across a large learning library. [onedr0p's profile](https://github.com/onedr0p) is a reference for using selected repositories as entry points to infrastructure work. The profile copy and banner in this repository are original.
