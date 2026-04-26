# OpenConveyor

**Run AI coding agents on your own Kubernetes cluster. Safely.**

OpenConveyor is a Kubernetes-native orchestrator that runs AI coding agents
as isolated, one-shot Jobs — least-privilege by default, trigger-agnostic,
agent-agnostic. No cloud dependency, no control plane to host, no vendor
lock-in.

[**openconveyor.ai →**](https://openconveyor.ai)

---

## Why

Letting an AI agent loose on your code is easy. Letting it loose *safely* —
with the exact secrets it needs, the exact hosts it can reach, and a hard
timeout — is the actual job. OpenConveyor makes that the default:

- **Default-deny egress.** A `NetworkPolicy` is generated per Task; the
  agent talks only to hosts you list.
- **Zero RBAC unless declared.** No service account token mounted unless
  the Task explicitly asks for cluster permissions.
- **Read-only secrets.** Projected as files on `tmpfs`, listed by name in
  the Task spec. Anything not listed is denied.
- **Mandatory timeout, hardened pod.** `runAsNonRoot`, read-only root FS,
  all caps dropped, `seccompProfile: RuntimeDefault`, `backoffLimit: 0`.

## Install

```sh
kubectl apply -f https://github.com/openconveyor/openconveyor/releases/download/v0.1.0/install.yaml
```

That's the whole installer — CRDs, controller, webhooks, RBAC.

## Reference agents

v0.1.0 ships three reference agents you can use immediately or fork as a
template:

| Agent | What it does |
| --- | --- |
| `agent-claude-implementer` | Clones a repo, runs Claude Code, opens a PR. |
| `agent-claude-reviewer` | Fetches a PR diff and posts a review comment. No push, no PR-open path. |
| `agent-claude-reporter` | Read-only — gathers data via the GitHub API and posts a summary as an issue comment. |

Swap in any container image that reads a prompt and exits.

## Triggers

`Task` is just a CRD — anything that can create one can dispatch an agent.
Worked examples in the main repo cover GitHub Issues webhooks, Linear
workflow-state webhooks, GitHub PR webhooks (reviewer), Claude Code
`/conveyor` slash commands, and stock Kubernetes `CronJob` for recurring
runs.

## Repositories

- [**openconveyor/openconveyor**](https://github.com/openconveyor/openconveyor)
  — operator, CRDs, reference agents, examples, ADRs.
- [**openconveyor/openconveyor-website**](https://github.com/openconveyor/openconveyor-website)
  — source for [openconveyor.ai](https://openconveyor.ai).

## Status

**v0.1.0** — first public alpha release (April 2026). Multi-arch images
(`linux/amd64` + `linux/arm64`) for the controller and reference agents
are published to `ghcr.io/openconveyor/`.

See the [v0.1.0 release notes](https://github.com/openconveyor/openconveyor/releases/tag/v0.1.0)
for the full feature list and known limitations.

## License

Apache 2.0.

Built by [Martijn Scholten](https://www.mrcontainer.nl/).

