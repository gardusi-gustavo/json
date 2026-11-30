# Identity and naming

One event, one name. The event suffix appears in the template, the consumer file,
the workflow, and the label.

## Convention

| Layer | Pattern | pull request | release | agent |
| --- | --- | --- | --- | --- |
| Template | `templates/event/<event>.yml` | `pull-request.yml` | `release.yml` | `agent.yml` |
| Consumer file | `.github/workflows/<event>.yml` | `event-pull-request.yml` | `event-release.yml` | `agent.yml` |
| Workflow name | `event-<event>` / `agent` | `event-pull-request` | `event-release` | `agent` |
| Job id | `ci` / `release` / `agent` | `ci` | `release` | `agent` |
| Label | `source:<class>` | `source:pr` | `source:release` | `source:comment` |
| Branch | `workflow/<change>` | `workflow/callers` | `workflow/callers` | `workflow/callers` |

The caller job stays `ci` for pull requests so the required check context remains
`ci / ci`.

## Why flat files

GitHub does not traverse subdirectories under `.github/workflows`, and `uses:`
only accepts `.github/workflows/<file>.yml`. The folder structure lives in
`yaml/templates/event/`; consumers receive flat caller files.

## Repository axes

| Repository | Axis | Holds |
| --- | --- | --- |
| `yaml` | templates and reusable logic | `event-*`, `agent`, `experimental-*` |

`workflow-event`, `workflow-manual`, and `workflow-scheduled` are retired. Their
active content moved to `yaml` and the governance records.

Job names live in workflows and labels, not in credentials. There are no bot
accounts and no bot tokens.

## Who runs what

- Workflows run as `github-actions[bot]`, scoped to the repository.
- The operator pushes and merges over SSH and the UI.
- Automation prepares a branch and a pull request; a human opens or merges it so
  `pull_request` CI runs.

## Related

- [Workflow permissions](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/workflow-permissions.md)
- [Auth policy](https://github.com/gardusi-gustavo/json/blob/main/governance/auth.json)
