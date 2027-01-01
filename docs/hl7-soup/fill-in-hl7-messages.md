# Fill in an HL7 message as a form

The panel at the right of HL7 Soup shows the fields of the selected segment. It has two views:

- **Rows** shows every part of the segment on a line of its own, with its HL7 path. HL7 Soup starts with this view.
- **Form** has one box for a whole name, address, phone number, ID, or date. You type it the way you would write it on paper, and HL7 Soup puts each part in its place in the message.

[![A PID segment as a form: the name William A Smith III in one box, with the words first, middle, last, and suffix under it](images/hl7-form.webp)](images/hl7-form.webp)

## Switch to the form

1. Click the icon with the sliders at the top right of the panel.
2. Under **View**, choose **Form**.

The panel changes at once, and HL7 Soup remembers your choice. Choose **Rows** to go back.

The form starts with the patient, the `PID` segment. When you go to another message, it stays on the segment that you chose.

It leaves out what nobody fills in: the separators in `MSH-1` and `MSH-2`, and the set ID of a segment that is in the message only once. **Add another field**, at the end of the form, adds the set ID when you need it.

| Setting | What you can choose |
| --- | --- |
| **View** | **Rows** or **Form**. |
| **Empty fields** | **Hide** leaves out the fields that have no value, in both views. In the form, a box at the end adds any other field of the segment. |
| **Look**, **Spacing**, **Parts of a name** | How the form looks. The choices are the same as in HL7 Soup Inferno and HL7 Soup on Record: see [Choose how the form looks](open-and-read.md#choose-how-the-form-looks). |

## Type a value on one line

| Field | You type | The message gets |
| --- | --- | --- |
| Name, `PID-5` | `Dr. Maria Elena Lopez-Garcia, MD` | `Lopez-Garcia^Maria^Elena^^Dr.^MD` |
| Address, `PID-11` | `128 maple st apt 4b, dayton oh 45402` | `128 Maple St Apt 4B^^Dayton^OH^45402` |
| Phone, `PID-13` | `937 555 0142` | `(937)555-0142` |
| Date of birth, `PID-7` | `3/14/1972` | `19720314` |
| Date and time, `MSH-7` | `Mar 3 2026 9:14 am` | `202603030914` |
| Doctor, `PV1-7` | `Dr. Anil Patel (4777)` | `4777^Patel^Anil^^^Dr.` |
| Code, `PID-8` | `fem`, then **Enter** | `F` |

- While you type a name, small words under it show what became of each part. If one is wrong, click it and pick the right one.
- A field with a table of codes offers its list. Type a code or a part of its meaning.
- You can also type or paste the HL7 text of a field, such as `Miller^Susan^Mary`.
- **Enter** goes to the next box. **Esc** takes back what you typed in this one.

## See and change every part

- The arrow to the left of a field opens its parts, each in a box of its own. Click it again to fold them.
- A small number such as **+2** in a box counts the parts that one line can't show. Click it to see them. They stay as they are when you change the line.
- When a value can't be written on one line without losing something, the box says **see its parts**, and its parts are open below it.
- **+** adds another value of a field that can repeat, such as a second phone number. **Ctrl** and **+** do the same. To take a value out, empty its box.
- In a note, such as `NTE-3`, you can paste several lines. HL7 Soup writes the line breaks as `\.br\`.

Only the field that you change is written. The rest of the message stays as it was.

## Try it with a sample

Choose **Try these** at the top right, then **Type a name in a form and watch it split**. It opens a sample message in a tab of its own, so your files stay as they are.
