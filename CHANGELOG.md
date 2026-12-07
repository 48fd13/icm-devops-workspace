# Changelog

## 0.1.0 — unreleased

First release.

- One tool-agnostic workspace template under `template/`, with `AGENTS.md` as the single behavior and safety authority.
- 20 pipelines covering service onboarding, environment provisioning, onboarding maps, implementation and infrastructure change, infrastructure and release rollout, CI/CD platform changes, workload and data migration, drift and vulnerability remediation, incident response, credential rotation, major upgrades, recovery exercises, service decommission, service readiness, cost optimization, and security assessment.
- 37 one-pass workflows across development, infrastructure, CI/CD, operations, and knowledge transfer, including create workflows for Dockerfiles, Helm charts, Kustomize overlays, CI pipelines, GitOps applications, secret wiring, Terraform modules, and alert rules.
- Reference context: principles, discovery and validation checklists, provider notes, and tool notes. Every pipeline stage names the concrete context files it loads.
- Persistent runs with explicit finish, promotion, and archive.
- `scripts/init-workspace.py` (non-destructive by default) and `scripts/validate-kit.py`, standard library only.
- Docs for the model, ICM alignment, authoring, and safety; three example request traces.
- CC0-1.0 license.
- Output style rules in `AGENTS.md`: simple Markdown for chat, runs, and artifacts; tables only when rows are compared, small and without sentences in cells; one idea per line so changes show as small diffs.
- Conversation rules in `AGENTS.md`: answer first, one topic per reply, a numbered agenda when scope is broad, options with a recommendation for design choices.
- Question and decision IDs: open questions are `Q<n>`, answered ones become `D<n>` in a new `## Decisions` section of `RUN.md`.
- Collaboration in files: design and discovery topics live in `artifacts/topic-NN-<slug>.md`, with inline `> Human: …` comments.
- The person working with the agent is called "the human" throughout, so "user" stays free for the users of the systems being designed.
