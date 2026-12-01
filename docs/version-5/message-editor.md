# Working with messages in the HL7 Soup editor

Use the HL7 Soup editor to inspect messages and narrow a document to the ones you need. A filter in the editor changes the message list. To filter messages in an Integration Soup workflow, configure a filter in the workflow itself.

## Choose where the editor connects

Choose **local mode** to use the desktop app’s editor backend. Multiple windows can share that backend. Choose **remote mode** to connect the editor to a server. Check the connection before opening a document you intend to work on locally. To run ordinary background integration workflows, use the [workflow host](index.md#open-the-workflow-host).

## Filter the message list

Open a document, choose **Tools → Filters**, then use its filter menu:

| Choice | Example |
| --- | --- |
| **Add text filter** | Enter a field path such as `PID-3.1`, choose a comparison, and enter the ID you want to find. |
| **Add date filter** | Choose a date field such as `MSH-7` and a date comparison. Choose **invalid** to find malformed dates. |
| **Add message is valid filter** | Select the valid or invalid result to narrow the list by the editor's validation result. |

To see the excluded messages again, remove the filter using its **Remove filter** control. Other active filters may still narrow the list.

## Highlight a field or validate a message?

Choose **Tools → Highlighting** to open **Highlighting and Validations** for the active document. Use highlighting to draw attention to a field you regularly inspect. Use a validation rule when a condition should be treated as a problem: for example, a field is missing, empty, contains an invalid date, or has a value absent from a data table. Check the validation result separately from the visual highlight.

**Filter messages by validation** is also available from the editor's message menu. A valid result means the message passed the selected checks. Confirm acceptance separately with the receiving system.

For how an HL7 path addresses a segment, field, repetition, or component, see [HL7 paths](../integration-workflows/paths.md#hl7-paths-hl7-v2x).
