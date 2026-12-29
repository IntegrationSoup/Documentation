# Documentation Repository Guidance

## Scope
- This repo publishes `https://integrationsoup.github.io/Documentation/` using MkDocs.
- Documentation content lives under:
  - `C:\Users\jason\source\repos\Documentation\docs`

## Names
- What people build in Integration Soup is an `integration`, not a workflow. The program they build it in is the `Integration Soup Designer`: the full name first on a page, then `the designer`.
- The program that runs integrations is the `Integration Soup host`, then `the host`.
- Unchanged: page addresses, file and folder names in this repo, the file type `.hl7Workflow`, the server's `Workflows` folder, API routes, code names (`WorkflowFile`, `workflowInstance`), and GitHub's own workflows.
- Write the name of a button or page the way the public version of the product shows it.

## Extension Library Documentation
- Use the user-facing term `Extension Library`.
- Extension library docs should live under a dedicated section, preferably:
  - `docs/integration-workflows/extension-libraries/`
- Describe the feature's current behavior directly.
- Avoid contrast wording like `still`, `now`, `currently`, or `used to` unless the comparison is genuinely important to understanding the feature.
- Do not frame feature docs as a history of what changed; write them as product documentation for what the feature does.
- When documenting an extension library, include:
  - what it does
  - prerequisites
  - installer name and download URL
  - whether it uses a persistent out-of-process runner
  - any host/service account considerations

## Coordination
- Website/tutorial pages belong in:
  - `C:\Users\jason\source\repos\HL7SoupWebsite\HL7SoupWebsite`
- Extension implementation lives in:
  - `C:\Users\jason\source\repos\CustomActivities`

## Navigation
- If a new extension library section or page is added, make sure the MkDocs navigation picks it up cleanly.
- This repo uses `awesome-pages`, so section structure and `index.md` files matter.
- A section takes its name in the menu from its folder. To show another name, add a `.pages` file with a `title:` line to the folder and leave the folder as it is, so page addresses stay the same.

## Track work on the team board

If your session has the team's work-board tools connected (`list_items`, `log_progress`), track any task longer than a few minutes there:
1. Find or add the item for it.
2. Log progress as you go, and keep its short summary current.
3. Link the PRs and docs.
4. Mark it done with a final summary.

Never put secrets, customer data or full transcripts on the board. If the tools aren't connected, skip this.
