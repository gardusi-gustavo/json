# Local workspace

Conventions for keeping the public repositories on one machine, with SSH for the
operator and the built-in `GITHUB_TOKEN` for workflows.

## Layout

```text
~/github/
├── app/          devops, lottery, news, stocks, wiki
├── contract/     graphql, json, protobuf, sql, wit, xml
├── game/         crosswords, logic-grid, sudoku
├── package/      assembly, c, cpp, csharp, css, docker, go, haskell, html, java, lua, markdown, prolog, python, ruby, rust, shell, swift, terraform, typescript, wat, yaml, zig (23 repositories)
├── meta/         gardusi-gustavo
└── private/      optional, operator-only (SSH)
```

Rule: `github/<domain>/<repo>`. There is no automation access to `private`.

Applications own their data:

```text
app/stocks/
├── data/stocks/       dated datasets
├── schemas/           app-local envelope schemas
├── scripts/           build and verification
└── .github/workflows/ three event callers
```

Database-specific schema work belongs to `contract/sql`, not to the application.

## Credentials

| Identity | Method | Used for |
| --- | --- | --- |
| operator | SSH ed25519 | clone, push, tags, workflow files |
| workflows | `GITHUB_TOKEN` | everything inside a repository |

- No personal access tokens.
- No GitHub Apps.
- No cross-repository credentials.

SSH key: `~/.ssh/id_ed25519_github`, registered under **Settings → SSH and GPG keys**.

## Clone

```bash
mkdir -p ~/github/{app,contract,game,package,meta}
git clone git@github.com:gardusi-gustavo/yaml.git ~/github/package/yaml
```

The full list of repositories is in
[workspace.json](https://github.com/gardusi-gustavo/json/blob/main/governance/workspace.json).
Clone each one with its SSH URL; nothing else is required.

## Workflow surface

Every consumer repository carries exactly three callers:

```text
.github/workflows/event-pull-request.yml   pull_request
.github/workflows/event-release.yml        release
.github/workflows/agent.yml                issue_comment /agent
```

Logic lives in `yaml`, referenced at `release/v1`. No scheduled workflow is
installed in a consumer. Repository-specific behaviour lives in `scripts/` and
`infra/docker/`.

## Private repository

`gardusi-gustavo/private` is operator-only:

- accessible with the SSH key;
- no workflow, no automation, no `GITHUB_TOKEN`;
- never cloned by a bot.

## Troubleshooting

`fatal: repository not found` means the SSH key is not registered for the account
or the remote is still HTTPS. Check:

```bash
ssh -T git@github.com
git remote -v
```

A pull request created by `GITHUB_TOKEN` does not trigger the `pull_request`
workflow. That is expected: automation prepares a branch and a PR, and a human
opens or pushes it so CI runs.

A workflow edit rejected with a permissions error means the token being used is
not the operator's SSH key. Workflow files must be pushed over SSH.

## Related

- [Workflow permissions](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/workflow-permissions.md)
- [Operating model](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/operating-model.md)
