# Integration Folder and Source Control

## What this page covers

This page documents the integration folder as a black-box operational feature:

- where the current integration files live
- when Integration Soup writes files there
- when Integration Soup imports files from there
- how this interacts with source control and deployment tooling

It focuses on runtime behavior, file flow, and deployment interaction at the product boundary.

---

## Operational model

```mermaid
flowchart TD
    A[Integration edited in Integration Soup] --> B{History and archive saving enabled?}
    B -- yes --> C[Current .hl7Workflow file written to integration folder]
    B -- no --> D[No automatic write to integration folder]
    C --> E[Source control sees a normal file change]
    F[External tool copies integration file into integration folder] --> G{Folder import mode}
    G -- Off --> H[No import]
    G -- On restart --> I[Import next time the host starts]
    G -- Automatic --> J[Detect file while host is running]
    J --> K[Import when the file is ready]
    I --> K
```

---

## What the integration folder is

The integration folder is the host's local folder of current integration files.

For the standard Integration Host application name, it resolves under the host's program-data area as:

```text
%ProgramData%\popokey\HL7SoupIntegrationServer\Workflows
```

Treat this folder as the current working set of integrations for the host.

Important boundary:

- This is the folder source control and deployment tooling should work with.
- It is not the same thing as the internal history archive.

## Integration folder vs. history archive

These are different stores with different purposes:

- Integration folder:
  current integration files, one current file per integration, suitable for source control and deployment
- History archive:
  version history used by the **Versions** tab (Workflow History in version 4), stored separately, not the recommended target for source control deployment

In practice, source control normally tracks the integration folder, not the history archive.

---

## Save behavior

Integration Soup can write the current integration file back to the integration folder.

This happens when history and archive saving is enabled.

Operationally:

- one current `.hl7Workflow` file is maintained per integration
- the file name is normalized to the integration ID
- saving an integration updates that current file in the integration folder
- historical versions are stored separately in the history archive, not as versioned files in the integration folder

This means:

- if the integration folder is also a git working copy, a normal save appears as a normal modified file
- if the integration folder is a sync target, external tooling can detect the updated file and publish it elsewhere

Automatic export to the integration folder comes from history and archive saving. When that setting is disabled, the integration folder continues to act as an import and deployment folder.

---

## Delete behavior

When an integration is removed from the host, Integration Soup removes the corresponding current `.hl7Workflow` file from the integration folder.

This means:

- source control sees a normal file deletion
- deployment tooling can propagate that deletion if the deployment process is designed to do so

History entries are managed separately from the current integration file.

---

## Import behavior

Integration Soup can import integration files that are placed into the integration folder.

Accepted file types:

- `.hl7Workflow`
- `.soupworkflow`

Important runtime behavior:

- importing is local-file based only
- normal integration validation and licensing rules still apply
- if a dropped file is not named after the integration ID, Integration Soup can normalize the file name after reading it
- older or unchanged files are ignored
- newer files replace the currently loaded integration with the same integration ID
- invalid, corrupt, or partially copied files may be skipped and retried later

A dropped file still goes through the normal import path and is treated as a real import.

---

## Import modes

The host supports three import modes for the integration folder:

### `Off`

- no startup import
- background import remains disabled

Use this when the folder is used only as an export target, or when another process stages files there but import should remain disabled.

### `On restart`

- the directory is scanned when the host starts
- files dropped in while the host is already running are not imported until the next restart

This is the default mode.

Use this when you want controlled rollout tied to service restarts.

### `Automatic`

- the directory is scanned when the host starts
- new or updated files can also be imported while the host is running
- the host detects new files locally and imports them when they are ready

Use this when external deployment tooling copies integration files onto the machine and you want those changes to load without waiting for a restart.

---

## What this means for source control

Source control works with Integration Soup by managing files around the integration folder.

Two common patterns are:

1. The repository working copy is the integration folder.
2. The repository lives elsewhere and a separate sync or deployment step copies integration files into the integration folder.

Both patterns are valid.

The important rule is:

- Integration Soup owns the local import and export of integrations.
- Source control tooling owns commit, push, pull, branch, review, and deployment behavior.

---

## Operational recommendations

- If you want Integration Soup saves to appear as tracked file changes, enable history and archive saving.
- Use the integration folder as the managed current-state folder.
- Prefer complete-file replacement over partial in-place writes.
- If possible, copy to a temporary file name and rename into place once the file is complete.
- Decide explicitly how deletions should be handled in your deployment process.
- Keep source control and deployment logic outside the Integration Soup host process.

## Related pages

- [GitHub Integration](github.md)
- [Generic Git Patterns](generic-git.md)
- [Deployment Patterns](deployment-patterns.md)
