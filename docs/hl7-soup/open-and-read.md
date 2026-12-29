# Open and read FHIR records and CDA documents

HL7 Soup Inferno reads FHIR records. HL7 Soup on Record reads CDA documents. Reading works the same way in both.

## Open a file

Do one of these:

- Drop files anywhere in the window.
- Choose **File → Open files…**
- Copy the text of a record or document, click outside of any field, and press **Ctrl+V**.

Each file gets a tab. Files of one kind that you open together share a tab, so that what they say about each other is found. A bulk export, which has a file for every kind of record, opens that way.

| Kind of data | What opens |
| --- | --- |
| **FHIR** | FHIR R4 in JSON, NDJSON (one record on each line), or XML: single records, bundles, lists, and exports. Files of DSTU2, STU3, R4B, and R5 open the way they were written, and [one button turns them into R4](fix-and-fill-in.md#files-of-other-fhir-releases). |
| **CDA** | CDA Release 2, with C-CDA 1.1, 2.1, 3, and 5. One document, or many. |
| **Packed files** | `.zip`, `.gz`, `.tgz`, and `.tar`. In a ZIP from a patient portal, the window finds the documents and leaves the web pages and pictures alone. |
| **A document inside something else** | Drop an HL7 v2 message (MDM or ORU) or the envelope of a web service on either window, and the CDA document inside it opens in Record. In Inferno, the story of a record with a file in it has a button that opens the file. |

A file can have 500 MB. If a file or a line of it can't be read, the window leaves it out and says which one and why.

## The parts of the window

Click something in one part, and the others go to the same place.

| Part | What it shows |
| --- | --- |
| **List** | The records of the file. Beside **Records** are the tabs **Problems**, **Compare**, and those for [servers and receivers](servers-and-receivers.md). |
| **Story** | What the selected record says, in plain English. |
| **Text** | The record as it stands in the file. In Inferno, switch between **JSON** and **XML**. |
| **Fields** | Every field with a name that you can read. With it stand its name in the standard and the HL7 v2 field that it goes with, such as `PID-5` for the name. |
| **Statistics** | What the selected field holds in every record of the file. |

On a phone, the parts are tabs at the bottom.

If you don't need the HL7 v2 names, choose **Tools → Hide the HL7 v2 names**.

## Choose how the form looks

Click the icon at the top right of **Fields**, or choose **Tools → How the form looks…**, and pick what suits you. The form changes at once, and the window remembers your choice.

| Setting | What you can choose |
| --- | --- |
| **Look** | **Adapts to the width** puts the labels beside the boxes in a narrow form, and above them in a wide one. **Paper form** has boxes that touch, each with its label in the corner. **Labels beside** keeps the labels beside the boxes, in one column or two. |
| **Spacing** | **Compact** shows as many fields as fit. **Roomy** leaves plenty of space around them. **Normal** is in between. |
| **Parts of a name** | While you type a name, an address, or a dose, the window shows what it made of each word: **Tiny, under it** in the same box, or **On a line below**, which moves the other fields down. |

## Read the story

Select a patient, and the story brings together what the file has about them: problems, allergies, medications, the latest results, visits, and insurance. Select a visit, and you read its vital signs, its results beside their normal ranges, what was done, what was ordered, and the note.

- Click any fact to go to its record and its place in the text.
- Results outside of their normal range are marked **high** or **low**.
- A record that was entered in error, refuted, canceled, or not done says so first.
- The line above the story shows where the record belongs. Click a step to go up.

[![The story of one patient, and below it the JSON that it comes from](images/do-read-fhir.webp)](images/do-read-fhir.webp)

## Read a document the way it was written

In HL7 Soup on Record, two buttons above the story choose how you read a document:

- **Story** is the short version, made from the coded data.
- **Document** is the text that the author wrote, section by section, with its tables.

[![A discharge summary in HL7 Soup on Record, shown as the document that the hospital wrote](images/cda-viewer-document.webp)](images/cda-viewer-document.webp)

Some documents are a file of their own, such as a PDF or a scan. The window shows the file right there, and **Save it** saves it.

**File → Print this story…** prints what you read. With **Document** chosen, **Print the document…** takes its place. In the Mac app, printing is not available.

## See what a whole file holds

Click the name of the file, above the story. You get a page about the whole file: how many records of each kind it has, how old the patients are, when things happened, what is worth a look, and the most common problems and medications. Every number and every bar is a button that shows its records in the list.

With no single record selected, **Fields** shows how often each field is filled in, and with what. Before you build an interface, you know which fields to count on.

[![A made-up export of 102,116 records, seen as a whole](images/fhir-viewer-export.webp)](images/fhir-viewer-export.webp)

## Choose how the list is sorted

| View | What it is good for |
| --- | --- |
| **By patient** (Inferno), **By section** (Record) | Reading. Inferno puts each patient's visits together, with what was found at each one. Record follows the sections of the document. |
| **By type** | All results together, all visits together, and so on. |
| **Table** | One row for each record and one column for each field. Click a column to sort by it, or a cell to select it. **Copy for Excel** copies the table. |
| **As loaded** | The order of the file. |

## Search

The search box is at the top. **Ctrl+K** takes you there. It understands words, and more:

| You type | The list shows |
| --- | --- |
| `miller` | Records with this word, and what belongs to a patient of this name |
| `a1c > 7` | Results of this test above 7. `<`, `>=`, `<=`, and `=` work too, and so do everyday names of tests, such as `bmi` or `glucose`. |
| <code style="white-space: nowrap">gender = female</code> | Records with this value in this field |
| <code style="white-space: nowrap">Patient.telecom</code> | Records in which this field is filled in |
| `visits` | One kind of record |
| `2026-11` | Records of this month. A year or a day works too. |
| `high` | Results marked high. `low` and `abnormal` work too. |

A word that the window doesn't know as a kind of record is searched for as text.

## Count what a field holds

Select a field and look at **Statistics**:

- It counts each value in the whole file. Click a value to see its records.
- Values that are not on HL7's list for the field are marked.
- Numbers become a chart. Values that are far from the rest are pointed out, such as a body temperature of 982 °F.
- When a search or a filter is on, only the records in the list are counted.

HL7, CDA and FHIR are registered trademarks of Health Level Seven International. Their use here does not constitute endorsement by HL7.
