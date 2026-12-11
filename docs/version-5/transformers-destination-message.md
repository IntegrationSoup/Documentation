# Transformers: the destination message beside the rows

When you open **Transformers** on a sender, the side panel's **Binding** tab shows the message the sender will send. You can see the transformer rows, the destination fields, and the outbound message template together, and check the result without going back to **Details**.

![Transformers open on an MLLP sender, with the message template and its Result in the Binding tab](images/transformers-destination-message.png)

## What the Binding tab shows

With **Transformers** open on a sender that has a message template, the **Binding** tab shows:

- **Destination Message:** the name and message type of the sender.
- **Message Template (outbound):** the sender's message template. It is the same template shown on the **Details** tab, so a change made here appears on **Details** too, and **Undo** reverses it in either place.
- **Result:** the message the template and the transformer rows produce for the current sample. Open **transformer results** under it to see each row.
- **Source:** a folded line at the bottom. Open it to see the source message below the Result.

Receivers, database senders, and senders without a message template show the source message in the **Binding** tab.

## Add a value to the message

Drag a field from the **Source** tree and drop it where you want it:

| Drop it on | What it makes |
| --- | --- |
| The **Message Template** in the Binding tab | A binding in the template, at the place you dropped it. It appears as a pill you can change, format, follow, or delete. |
| A field in the **Destination** tree | A **Map** row in the transformer list. |

## When a row and the template write the same field

The sender fills its message template first, then runs the transformer rows on the result. If a row and a binding in the template both write the same field, the row's value is the one sent.
