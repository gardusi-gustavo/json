# Workflow permissions

Every workflow runs with the built-in `GITHUB_TOKEN`, scoped to the repository
that executes it. No personal access tokens, no GitHub Apps, no cross-repository
credentials.

## Declared permissions

| Workflow | Trigger | `permissions:` |
| --- | --- | --- |
| `event-pull-request` | `pull_request` | `contents: read` |
| `event-release` | `release` | `contents: write` |
| `agent` | `issue_comment` | `contents: write`, `pull-requests: write`, `issues: write` |
| `experimental-update` | `workflow_call` | `contents: write`, `pull-requests: write` |
| `reusable-backup` | `workflow_call` | `contents: read`, `actions: read` |
| `reusable-ingest` | `workflow_call` | `contents: write`, `pull-requests: write`, `issues: write` |
| `reusable-pages` | `workflow_call` | `contents: read`, `pages: write`, `id-token: write` |
| `reusable-agent` | `workflow_call` | `contents: write`, `issues: write`, `pull-requests: write` |

Nothing requests `administration`, `workflows`, `actions: write`, `secrets`, or
`packages` unless the job genuinely needs it.

## Consequences

- A pull request created with `GITHUB_TOKEN` does not trigger `pull_request`
  workflows. Automation prepares a branch and a PR; a human marks it ready or
  pushes to it so CI runs.
- A workflow cannot touch another repository. Cross-repository work is a human
  action, coordinated by an issue.
- Each repository owns its three callers; `yaml` stores the templates and
  reusable logic.
- The agent is comment-driven: only `/agent code` or `/agent adjust` invokes the
  model.

## Forbidden

| Permission | Reason |
| --- | --- |
| `administration` | repository creation, deletion, settings |
| `workflows` | workflow files are pushed by the operator over SSH |
| `actions: write` | run management is a UI action |
| `secrets` | no secret is managed by a workflow |
| `packages` | release publishing uses the repository token only when needed |

## Related

- [Auth policy](https://github.com/gardusi-gustavo/json/blob/main/governance/auth.json)
- [Identity and naming](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/identity-naming.md)
