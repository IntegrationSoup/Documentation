# Generic Git Patterns

## What this page covers

This page describes git-based patterns that work the same way across:

- GitHub
- GitLab
- Azure DevOps Repos
- Bitbucket
- self-hosted git servers
- local-only git repositories

The concepts also apply to other source-control systems that can keep a local folder in sync with a controlled version history, but the examples here assume git.

---

## The core rule

Treat Integration Soup's integration folder as the runtime folder of current integration files.

Source control can either:

- be the working copy in that folder
- or publish files into that folder from somewhere else

Integration Soup never needs to know which git platform you use. It only sees files arriving in or being written to the local integration folder.

---

## Common patterns

| Pattern | How it works | Best when | Trade-offs |
|---|---|---|---|
| Direct working copy | The git working copy is the integration folder | Single host, manual ops, straightforward source control | `.git` metadata lives in the integration folder |
| Repository plus sync step | The repo lives elsewhere and a script copies integration files into the integration folder | Repositories that contain docs, scripts, CI/CD, or multiple assets | Requires a separate deploy or sync step |
| Central repo plus deployment pipeline | A central repo publishes integration files to one or more hosts | Multiple environments, multiple hosts, controlled rollout | More moving parts and stronger operational discipline required |

---

## Pattern 1: direct checkout into the integration folder

This is the simplest pattern.

Operationally:

- clone the repository directly into the integration folder
- let Integration Soup save integration files into that working copy
- use normal git status, commit, push, pull, and branch operations outside the product

Benefits:

- very little glue code
- easy to reason about
- good fit for a primary authoring host

Watch-outs:

- host-specific files should not be mixed into the same repository unless that is intentional
- if several people or processes edit the same host directly, git conflict handling remains an external operational concern

---

## Pattern 2: repository elsewhere plus sync into the integration folder

This pattern separates repository structure from runtime structure.

Operationally:

- keep integration files in a repository folder such as `workflows/`
- use a script, pipeline, or deployment tool to copy them into the integration folder
- let Integration Soup import from the integration folder according to its configured import mode

Benefits:

- repository can hold related assets without placing them in the runtime folder
- easier to package and deploy the same set of integrations to multiple hosts

This is often the best pattern for shared repositories or controlled release processes.

---

## Pattern 3: central repository plus coordinated deployment

This is the most scalable pattern.

Operationally:

- one central repository stores the approved integration files
- review and approval happen in source control
- a deployment step publishes the approved set of integrations to one or more target hosts

Use this when:

- several hosts must stay aligned
- environments such as test, staging, and production exist
- the rollout of integrations should be coordinated instead of copied manually

This is the pattern most teams eventually move to.

---

## How this maps to other git platforms

The platform changes, but the operational model stays the same.

Examples:

- GitLab:
  repository plus GitLab CI job or runner copies integration files to the host
- Azure DevOps:
  Azure Repos plus pipeline agent copies integration files to the host
- Bitbucket:
  repository plus pipeline or external runner copies integration files to the host
- self-hosted git:
  repository plus scheduled pull, webhook listener, or deployment script copies integration files to the host

The important design question is not the git brand. It is:

- where the authoritative integration files live
- how they reach the host's integration folder
- whether the host imports them automatically or on restart

---

## Practical recommendations

- Start with direct working copy when simplicity matters most.
- Move to repository-plus-sync when the repo needs to hold more than just integration files.
- Move to coordinated deployment when several hosts or environments must stay consistent.
- Keep deletion behavior explicit.
- Keep deployment logic outside Integration Soup.

## Related pages

- [Integration Folder and Source Control](workflow-directory.md)
- [GitHub Integration](github.md)
- [Deployment Patterns](deployment-patterns.md)
