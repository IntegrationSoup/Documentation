# Fix and fill in records

Everything on this page works online and in the installed versions. **Undo** (**Ctrl+Z**) takes back any change, also one that was made in thousands of records at once.

## Fix the same mistake everywhere

The **Problems** tab lists what is wrong in the file. The same mistake in 48 records is one line.

1. Open **Problems**.
2. Read the line. It says what is wrong, in how many records, and in which field. Click the number to list those records, or a name to go to that record.
3. Click the button in the line. It repairs the mistake in every record of the line.

**Fix all** makes all repairs at once. It leaves out the ones that a person has to look at first, such as taking a part of a record out.

[![The Problems tab: one line for each kind of mistake, with a button that repairs it](images/do-check-fhir.webp)](images/do-check-fhir.webp)

What the lines are based on is described in [What is checked](what-is-checked.md).

## Type a value on one line

In **Fields**, type the whole value on one line, the way you would write it on paper. The window splits it into its parts and shows them below, so you see at once whether it understood you.

| Field | You type | It becomes |
| --- | --- | --- |
| Name | `Dr. Maria Elena Lopez-Garcia, MD` | title Dr., first name Maria, middle name Elena, last name Lopez-Garcia, suffix MD |
| Address | `128 maple st apt 4b, dayton oh 45402` | street 128 Maple St Apt 4B, city Dayton, state OH, ZIP 45402 |
| Date | `3/14/1972` or `Mar 14 72` | March 14, 1972 |
| Phone | `937 555 0142 mobile` | (937) 555-0142, a cell phone |
| Result | `98.6 F` | 98.6 °F, with its code |
| How to take it | `1 tab po bid with food` | 1 tablet, by mouth, twice a day, with food |

- When a part is not right, click it and say what it is.
- What one line can't show is listed in rows below it, and it stays as it was when you change the line.
- Fields that take a code offer HL7's list and everyday words. Pick one, and the code is filled in.
- **Ctrl** and **+** add another value of the same field. **Ctrl+Delete** takes a value out.

You can also type in the text of the record, in JSON or XML. The other parts follow as soon as the text is whole again.

In HL7 Soup on Record, the text of the document follows when you change a field. Change the dose of a medication, and the table that people read says the new dose too.

## Add records by typing them

The line below the list adds records. Select the patient or the visit that they belong to, type what you want to add, check what the window made of it, and press **Enter**.

| You type | It adds |
| --- | --- |
| `new patient Ana Cruz, 45 y/o, F, 12 Oak St, Dayton OH 45402, 937-555-0142, speaks Spanish` | a patient. The parts can stand in any order. In Record, it starts a document for that patient. |
| `bp 120/80 hr 72 rr 16 t 98.6 spo2 98%` | five vital signs |
| `weight 178 lb, height 5'6"` | a body weight and a body height |
| `a1c 7.2` | a lab result, with its code and unit |
| `lisinopril 10 mg once a day` | a prescription |
| `left knee pain since May` | a problem |
| `had breast cancer in 2015` | a problem that is over |
| `penicillin allergy, hives` | an allergy with its reaction |
| `NKDA` | that no drug allergies are known |
| `flu shot today` | a vaccination |
| `quit smoking 5 years ago` | the smoking status |
| `mother had breast cancer at 45` | an illness in the family |
| `ER visit last night with chest pain` | a visit and its reason |
| `refer to cardiology for chest pain` | a referral |

Separate entries with a comma: `BP 128/82, allergic to latex, rash, asthma since 2019`. What the window can't place, it says, and leaves in the box.

Medicines, tests, and problems get their codes. What has no [free SNOMED CT code](what-is-checked.md#what-is-not-checked), such as a chest X-ray, is added in words.

The list beside the line has everything that can be added, one kind of record at a time.

[![Two readings and an allergy, typed on one line](images/fhir-viewer-quick.webp)](images/fhir-viewer-quick.webp)

### Paste a whole note

Paste a note into the same line. Its problems, medicines, allergies, vaccines, and measurements become records. Headings such as `Medications:`, `Allergies:`, and `Plan:` tell the window what the lines below them are about.

1. Select the visit that the note belongs to. In Record, select the patient.
2. Paste the note into the line. The window shows each record that it found.
3. Compare them with the note, and press **Enter**. All of them are added together.

An assessment can carry ICD-10 codes: `T2DM (E11.65) - increase metformin to 1000 mg BID` adds the problem with that code, and the prescription. Words such as "for 5 days" and "since yesterday" count from the day of the visit that is selected.

What the window does not understand stays in the box, with a line that says so. What it can't be sure of stays there too: for "history of asthma" it asks whether that is over, so type "had asthma" or "has asthma".

[![A pasted note, and the twelve records that were found in it](images/fhir-viewer-note.webp)](images/fhir-viewer-note.webp)

Try it with a sample note: [in Inferno](https://hl7soup.integrationsoup.com/inferno/?tour=note) or [in Record](https://hl7soup.integrationsoup.com/record/?tour=note).

## Start a new patient or a new document

- In Inferno, choose **File → New patient**.
- In Record, choose the kind of document in the **File** menu: summary of care (CCD), referral, discharge summary, consultation note, progress note, history and physical, or transfer summary. It starts with the sections that C-CDA asks for. Fields with a star have to be filled in.

## Compare two files

Use it for the export before and after a change to an interface, or for this month's summary and the last one.

1. Choose **Tools → Compare two files…**, or open the **Compare** tab.
2. Under **From** and **To**, pick the two files. You can pick one patient or one document of a file.
3. Narrow the list with **New**, **Gone**, and **Changed**, or with a field instead of **Every field**.

Each difference shows the old value beside the new one. **Copy for Excel** copies the whole list.

A CDA document and a FHIR file can be compared too, in what both can say.

**Tools → Compare two records…** puts two records side by side, field by field.

[![What a change to an interface did to 60 made-up patients](images/fhir-viewer-compare.webp)](images/fhir-viewer-compare.webp)

## Take the names out before you share a file

1. Choose **Tools → Anonymize this file…**
2. Pick what to replace: names, dates, ID numbers, phone numbers and email, addresses, clinicians, and the same things inside notes and text. The box shows what is there and what it becomes.
3. Choose **Make an anonymized copy**. It opens in a new tab. Your file stays as it is.

The same person gets the same new name everywhere. Dates move by whole weeks, so the time between two visits and the age at each of them stay true. Attached files that are not plain text are left out of the copy.

!!! warning "Read the copy before you share it"
    A program can't know every name in a free text. Read through the notes before you share data about real people. An anonymized copy is made for testing. It is not a certificate that nobody can be recognized.

## Files of other FHIR releases

HL7 Soup Inferno works in FHIR R4. A file of DSTU2, STU3, R4B, or R5 opens the way it was written, and nothing in it changes by itself. A line above the file names the release.

1. Click **Turn it into R4**. The whole file is turned in one step.
2. A box says what changed. Where R4 has no field for something, HL7 has an extension for it, and the value is kept there.

**Undo** brings the old file back, letter by letter. Notes that somebody wrote into the JSON as comments, which only DSTU2 allowed, are left out, and the box says so. HL7 Soup Inferno writes R4 only.

## Learn what a system really sends

**Tools → Learn an interface from this file…** looks at every record of one kind and lists what they have in common: which fields are always there, what they hold, and which records don't fit. **Save as a FHIR profile** saves the result as a file that other FHIR tools can check against.

## Save

**File → Save** (**Ctrl+S**) saves the file. What you didn't touch is saved exactly as it came, letter by letter. That includes a line that couldn't be read.

In HL7 Soup Desktop, **Save** writes the file that you opened, and **File → Save as…** makes a new one. When there is no file to write, as for something you pasted or started new, **Save** asks where it goes. In a browser, the file goes to the download folder.

Several files that you opened together are saved in one ZIP file. A file that couldn't be read isn't in it, so keep the original.

HL7, CDA and FHIR are registered trademarks of Health Level Seven International. Their use here does not constitute endorsement by HL7.
