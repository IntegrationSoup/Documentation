# Working with messages in the HL7 Soup editor

Use the HL7 Soup editor to inspect messages and narrow a document to the ones you need. A filter in the editor changes the list you are looking at. It does **not** configure a receiver or a filter in an Integration Soup workflow.

## Choose where the editor connects

In local desktop mode, the app starts its own editor backend. Multiple windows can share it. In remote mode, the app uses the server you select instead of starting that local backend. Choose the intended server before working with a document: a desktop window is not by itself proof you are using a local backend. To run ordinary background integration workflows, use the [workflow host](index.md#open-the-workflow-host).

## Filter the message list

Open a document, choose **Tools → Filters**, then use its filter menu:

| Choice | Example |
| --- | --- |
| **Add text filter** | Enter a field path such as `PID-3.1`, choose a comparison, and enter the ID you want to find. |
| **Add date filter** | Choose a date field such as `MSH-7` and a date comparison. To find malformed dates, choose the **invalid** comparison rather than comparing to a date value. |
| **Add message is valid filter** | Select the valid or invalid result to narrow the list by the editor's validation result. |

To see the excluded messages again, remove the filter using its **Remove filter** control. Other active filters may still narrow the list.

## Highlight a field or validate a message?

Choose **Tools → Highlighting** to open **Highlighting and Validations** for the active document. Use highlighting to draw attention to a field you regularly inspect. Use a validation rule when a condition should be treated as a problem: for example, a field is missing, empty, contains an invalid date, or has a value absent from a data table. A visual highlight alone is not a validation result.

**Filter messages by validation** is also available from the editor's message menu. A valid result is relative to the checks and rules in use; it does not show that a receiving clinical system will accept the message.

For how an HL7 path addresses a segment, field, repetition, or component, see [HL7 paths](../integration-workflows/paths.md#hl7-paths-hl7-v2x).
