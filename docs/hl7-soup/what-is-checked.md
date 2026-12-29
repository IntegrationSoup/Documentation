# What is checked

HL7 Soup Inferno and HL7 Soup on Record check a file when you open it and check each change you make. This happens in the window, on your own computer. No record is sent anywhere to be checked.

The **Problems** tab shows the result. An error breaks a rule of the standard. A warning is allowed but unusual. A remark is advice. Lines that say **our own check** come from HL7 Soup and not from the standard.

At the bottom of the tab, **What was checked, and what was not** lists what was done for the file that is open.

## FHIR records

| Checked | What the window looks at |
| --- | --- |
| **The form** | Names of fields and where they belong, fields that have to be there, how dates, times, and numbers are written |
| **Codes** | The code lists that HL7 publishes with FHIR R4, and units |
| **Links** | Whether the records that others point at are in the file |
| **Rules** | The written rules of FHIR R4, such as "a problem that has ended can't be active" |
| **US Core 6.1** | What US Core asks for on top of FHIR. **+ US Core** at the top of the tab turns it on and off. |
| **Common sense** | What no rule asks for: births in the future, visits that end before they start, readings that no body has, two patients with one number, typing mistakes in codes |

### Add another guide

A guide says what a country, a payer, or a project asks for on top of FHIR. Choose **Guides…** at the top of the **Problems** tab:

- Search HL7's public list, for example for `blue button`, `cancer`, or `New Zealand`, and choose **Add**.
- For a guide that is not public, choose **Add one from a file…** and pick its package (`.tgz`).

The window fetches the list and the guides that you add from packages2.fhir.org. What you search for stays in the window, and nothing about your records goes there.

## CDA documents

| Checked | What the window looks at |
| --- | --- |
| **The form** | Every element and attribute, their order, what has to be there and how often, how dates, numbers, and codes are written |
| **C-CDA** | The templates of C-CDA with their written rules, each in the release that the document names: 1.1, 2.1, 3, or 5. **+ C-CDA** at the top of the tab turns it on and off. |
| **The text** | The tags in the text of each section, and links from the coded data into the text |
| **Common sense** | Codes that can't be from the list they name, entries that say another number than the text beside them, days that don't exist, readings that no body has |

[![The mistakes in a care summary, each with its repair](images/do-check-cda.webp)](images/do-check-cda.webp)

## What is not checked

- **It is not HL7's own validator, and it is not a certificate.** It finds the mistakes that matter in daily work and explains them in plain English. When a partner asks for the result of the official validator, run that one as well.
- **Codes of LOINC, SNOMED CT, RxNorm, and ICD-10** are known for everyday medicines, tests, and problems. For the rest, the window sees whether a code can be from the list, not whether it exists and means what its words say.
- **SNOMED CT** needs a license, except for a free set of its codes. The windows hold that free set. A code outside it is neither filled in nor called wrong, and what your file has stays as it is. HL7's own check of C-CDA 2.1 asks for such a code in a group of vital signs, so a group that you add gets a remark about it.
- **Records of guides that are not added** are checked against FHIR R4 only. The list at the bottom of the tab says how many there are.

## Ask a FHIR server for a second opinion

*Installed versions.* Many FHIR servers, such as HAPI FHIR, check records with HL7's official validator. If you [added such a server](servers-and-receivers.md#add-a-fhir-server), open **Ask a FHIR server for a second opinion** in the **Problems** tab and choose one record or all of them. You then see what the server found that HL7 Soup did not, and the other way around.

This sends the records to that server. Ask only a server that may have them.

HL7, CDA and FHIR are registered trademarks of Health Level Seven International. Their use here does not constitute endorsement by HL7.
