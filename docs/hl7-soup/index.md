# HL7 Soup Inferno and HL7 Soup on Record

HL7 Soup has three windows, one for each kind of healthcare data:

| Window | What it opens |
| --- | --- |
| **HL7 Soup** | HL7 v2 messages, such as ADT, ORM, and ORU. See [Working with messages in the HL7 Soup editor](../version-5/message-editor.md) and [Fill in an HL7 message as a form](fill-in-hl7-messages.md). |
| **HL7 Soup Inferno** | FHIR records in JSON, NDJSON, or XML: one record, a bundle, or a whole export. |
| **HL7 Soup on Record** | CDA documents, including C-CDA: care summaries (CCD), discharge summaries, referral notes, and others. |

They are one product. One HL7 Soup license opens all three, online and installed.

During the last five days of a trial of HL7 Soup Desktop, a small card shows once a day when the trial ends. It has a link to buy a license and a button to enter its number.

Except for the first one below, these pages explain the windows for FHIR and CDA. Both are laid out like HL7 Soup: a list, the text of the file, its fields, and statistics. Beside them is the story, which says in plain English what the selected record means.

[![HL7 Soup Inferno with a made-up clinic open: the list of patients, the story of one patient, the JSON, the fields, and the statistics](images/fhir-viewer.webp)](images/fhir-viewer.webp)

## In this section

- [Fill in an HL7 message as a form](fill-in-hl7-messages.md): type a whole name, address, or date in one box in HL7 Soup.
- [Open and read](open-and-read.md): what the windows open, the story, the document as it was written, searching, the table, and the page about a whole file.
- [Fix and fill in](fix-and-fill-in.md): fix a mistake everywhere at once, type records on one line, write new documents, compare files, take names out, and turn files of other FHIR releases into R4.
- [Servers and receivers](servers-and-receivers.md): ask a FHIR server, send records and documents, and receive them.
- [What is checked](what-is-checked.md): the rules behind the **Problems** tab, and what they do not cover.

## Go from one window to another

Click the logo at the top left and pick a window.

You can also paste text or drop a file into any of the three. The window looks at what is inside, not at the file name:

| What it finds | Where it opens |
| --- | --- |
| JSON or XML with FHIR records | HL7 Soup Inferno |
| XML with a CDA document | HL7 Soup on Record |
| Text that starts with `MSH` | HL7 Soup. Inferno and Record show a button that opens it there. |

## The icons in the title bar

The title bar is the same in all three windows:

- The speech bubble sends us feedback.
- **Try these** lists short guided tours.
- The sun or moon at the far right changes between **Light**, **Dark**, and **System**, which follows your computer.

## Where the windows run

| | Online | HL7 Soup Desktop | Integration Soup |
| --- | --- | --- | --- |
| **Open it** | [hl7soup.integrationsoup.com/inferno/](https://hl7soup.integrationsoup.com/inferno/) and [/record/](https://hl7soup.integrationsoup.com/record/) | Click the logo. Windows and Linux also have a menu entry for each window. | Click the logo, or add `/hl7soupweb/inferno/` or `/hl7soupweb/record/` to the address of the server. |
| **Read, search, fix, compare, check** | Yes | Yes | Yes |
| **Servers, senders, receivers** | Practice ones, inside the page | Real ones | Real ones, for administrators |
| **Your files** | Stay on your computer. Nothing is uploaded. | Stay on your computer until you send something. | Stay in your browser until you send something. |

On Windows, the setup asks which of the three you want in the Start menu and on the desktop. All three are installed, and each opens the others. To change it later, find HL7 Soup in the Windows list of installed apps and choose **Modify**.

When HL7 Soup Desktop is [connected to a server](../version-5/message-editor.md#choose-where-the-editor-connects), the windows come from that server:

- The server has to have them. If the window says **Page not found**, choose **Self-hosted on this computer** in the **Desktop connection settings**, or use a server that has them.
- A FHIR record or CDA document that you double-click on your computer isn't passed on to a server. Choose **Open** in the window, or drop the file into it.

## Try it with made-up patients

All three windows come with made-up files, so you can look around without data of your own. **Try these**, at the top right, lists short guided tours. Each opens a made-up file and goes straight to one thing worth seeing. For HL7 Soup Inferno and HL7 Soup on Record, the links below start the same tours online.

HL7 Soup:

- Type a name in a form and watch it split
- Read a message in plain words
- Pick a code from its table
- Spot the odd values in 1,000 messages
- Find the critical lab results in 1,000 messages
- Show only the messages with a mistake
- See what changed between two versions of a message
- Replace the patient with a made-up one

HL7 Soup Inferno:

- [Read a whole visit as one story](https://hl7soup.integrationsoup.com/inferno/?tour=visit)
- [Type a name and watch it split](https://hl7soup.integrationsoup.com/inferno/?tour=name)
- [Fill in a new patient, line by line](https://hl7soup.integrationsoup.com/inferno/?tour=new)
- [Add readings and an allergy by typing them](https://hl7soup.integrationsoup.com/inferno/?tour=quick)
- [Paste a note and turn it into records](https://hl7soup.integrationsoup.com/inferno/?tour=note)
- [Fix 139 mistakes at once](https://hl7soup.integrationsoup.com/inferno/?tour=mistakes)
- [Spot the readings that cannot be right](https://hl7soup.integrationsoup.com/inferno/?tour=odd)
- [See what a change to an interface did to 60 patients](https://hl7soup.integrationsoup.com/inferno/?tour=compare)
- [See 100,000 records at a glance](https://hl7soup.integrationsoup.com/inferno/?tour=glance)
- [Ask a server for everybody called Miller](https://hl7soup.integrationsoup.com/inferno/?tour=ask)
- [Send a whole visit to a server](https://hl7soup.integrationsoup.com/inferno/?tour=send)
- [See a strict receiver refuse a patient, and say why](https://hl7soup.integrationsoup.com/inferno/?tour=receive)

HL7 Soup on Record:

- [Read a long document in half a minute](https://hl7soup.integrationsoup.com/record/?tour=read)
- [See it the way the hospital wrote it](https://hl7soup.integrationsoup.com/record/?tour=document)
- [Find the mistakes in a document, and fix 16 at once](https://hl7soup.integrationsoup.com/record/?tour=mistakes)
- [See what changed between two summaries](https://hl7soup.integrationsoup.com/record/?tour=compare)
- [Change a dose, and the document's text changes too](https://hl7soup.integrationsoup.com/record/?tour=dose)
- [Add a medication and a problem by typing them](https://hl7soup.integrationsoup.com/record/?tour=quick)
- [Paste a note and turn it into entries](https://hl7soup.integrationsoup.com/record/?tour=note)
- [Write a referral note, line by line](https://hl7soup.integrationsoup.com/record/?tour=new)
- [See 60 documents at a glance](https://hl7soup.integrationsoup.com/record/?tour=glance)
- [Find everybody with an A1c over 8 in 60 documents](https://hl7soup.integrationsoup.com/record/?tour=find)
- [Send a document in an HL7 message, the way hospitals do](https://hl7soup.integrationsoup.com/record/?tour=send)
- [See a strict receiver refuse a document, and say why](https://hl7soup.integrationsoup.com/record/?tour=receive)
- [Take the names out before you send a document on](https://hl7soup.integrationsoup.com/record/?tour=anonymize)

HL7, CDA and FHIR are registered trademarks of Health Level Seven International. Their use here does not constitute endorsement by HL7.
