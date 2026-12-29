# FHIR fields and codes

In an activity with the message type **FHIR** you address a field by its path, as you do in JSON, and you can also say what a field means. This page describes both, and what Integration Soup does with dates, codes, and numbers.

You seldom have to type a path. Drag a field from the message or from the field list, and the path is written for you. The field list has the fields that are used most, with their HL7 v2 counterparts, such as "Medical record number (MR)", PID-3.

## The parts of a path

Take this bundle, which holds a patient and a heart rate:

```json
{
  "resourceType": "Bundle",
  "type": "collection",
  "entry": [
    { "resource": {
        "resourceType": "Patient",
        "identifier": [
          { "type": { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "MR" } ] },
            "system": "http://hospital.example.org/mrn", "value": "12345" } ],
        "name": [
          { "use": "official", "family": "Miller", "given": [ "Susan", "B" ] },
          { "use": "maiden", "family": "Baker" } ],
        "telecom": [
          { "system": "phone", "use": "home", "value": "217-555-0147" },
          { "system": "email", "value": "susan@example.org" } ],
        "gender": "female",
        "birthDate": "1980-01-31" } },
    { "resource": {
        "resourceType": "Observation",
        "status": "final",
        "code": { "coding": [ { "system": "http://loinc.org", "code": "8867-4", "display": "Heart rate" } ] },
        "valueQuantity": { "value": 72, "unit": "beats/min" } } }
  ]
}
```

| Path | Value | What it says |
| --- | --- | --- |
| `Patient/name/family` | `Miller` | The record in the bundle, then its fields, separated by `/`. In a message that is one record, leave the record out: `name/family`. |
| `Patient/name[2]/family` | `Baker` | A number in brackets counts from 1. Without brackets you get the first one. |
| `Patient/name[last]/family` | `Baker` | The last one. |
| `Patient/name[maiden]/family` | `Baker` | Words in brackets choose by what an item is. |
| `Patient/identifier[MR]/value` | `12345` | The medical record number, wherever it is in the list. |
| `Patient/telecom[system=phone][use=home]/value` | `217-555-0147` | A field and its value choose too, and brackets can be combined. |
| `Patient/name/given[all]` | `Susan B` | All of them, with spaces for the parts of a name and commas for the rest. |
| `Patient/telecom[all]/value` | `217-555-0147, susan@example.org` | |
| `Observation[8867-4]/valueQuantity/value` | `72` | A result by its code. |
| `Observation[8867-4]/value` | `72 beats/min` | `value` stands for the field that the record has: `valueQuantity`, `valueString`, `valueCodeableConcept`, and so on. |
| `Observation[8867-4]/code` | `Heart rate` | A field that has fields of its own reads as people would write it. |

Some more words that you can use in brackets:

| Path | Chooses |
| --- | --- |
| `identifier[SS]`, `identifier[AN]`, `identifier[VN]` | An identifier by its type: the codes of HL7 table 0203 |
| `identifier[http://hospital.example.org/mrn]` | An identifier by its system |
| `telecom[phone]`, `telecom[home phone]`, `telecom[work email]` | A phone number or an email address by its system and its use |
| `address[home]`, `name[official]` | An address or a name by its use |
| `code/coding[loinc]`, `code/coding[snomed]` | A code by its code system |
| `extension[us-core-race]` | An extension by the last part of its address |
| `component[8480-6]` | A part of a result by its code, such as the systolic pressure of a blood pressure |

Names of fields and words in brackets are not case-sensitive. If a field does not exist, the error suggests what you may have meant: "Patient has no field 'nam'. Did you mean name?"

### Follow a reference

`$record` goes to the record that a reference points to, when it is in the same message:

| Path | Value |
| --- | --- |
| `Observation/subject/$record/birthDate` | The birth date of the patient that the result belongs to |

The value is empty when that record is not in the message. To get it from the server, use a [FHIR Sender](../sender-activities/fhir-sender.md) with the action **Read a record** and the reference as its **Record ID**.

## Write to a field

Map a value to a path, and Integration Soup adds whatever is missing along the way. Words in brackets are written as well: when you map a number to `identifier[MR]/value` and there is no such identifier yet, one is added with the type MR.

An empty value is not written, and whatever the field had before is removed. FHIR has no empty values, and servers refuse them.

What you do not map is sent as it is in the message. If you map only the value of a result, the code and the words of the sample, such as Glucose, stay beside it. Map them too, or remove them.

### From HL7 v2

You can map a whole HL7 v2 field, or one component of it.

| HL7 v2 | FHIR field | Result |
| --- | --- | --- |
| PID-7 `19800131` | `birthDate` | `1980-01-31` |
| OBR-7 `202601050830` | `effectiveDateTime` | `2026-01-05T08:30:00-05:00` |
| PID-8 `F` | `gender` | `female` |
| PID-3 `12345^^^HOSP&2.16.840.1.113883.19.5&ISO^MR` | `identifier[MR]` | type MR, value `12345`, system `urn:oid:2.16.840.1.113883.19.5` |
| PID-5 `Miller^Susan^B^^Mrs^^L` | `name[official]` | family Miller, given Susan and B, prefix Mrs |
| PID-13 `(217)555-0147^PRN^PH` | `telecom[phone]` | a home phone number |
| PID-16 `M` | `maritalStatus` | code M, Married |
| PV1-2 `I` | `class` | code IMP, inpatient encounter |
| OBX-3 `718-7^Hemoglobin^LN` | `code` | code 718-7 of LOINC, with its text |
| OBX-5 `13.50` | `valueQuantity/value` | `13.50`, with its last zero |
| OBX-8 `H` | `interpretation` | code H, High |
| OBX-11 `F` | `status` | `final` |
| ORC-2 `1234^EHR^2.16.840.1.113883.19.5^ISO` | `identifier` | value `1234`, system `urn:oid:2.16.840.1.113883.19.5`, assigned by EHR |
| TQ1-3 `BID` | `dosageInstruction/timing` | code BID, twice a day |

It works in the other direction too. A FHIR birth date that you map to PID-7 arrives as `19800131`, and `female` arrives in PID-8 as `F`. To get a whole field for HL7 v2, end the path with `$hl7`:

| Path | Value |
| --- | --- |
| `Patient/name/$hl7` | `Miller^Susan^B^^^^L` |
| `Patient/birthDate/$hl7` | `19800131` |
| `Patient/gender/$hl7` | `F` |

You seldom have to type that either. Drop a FHIR field on an HL7 v2 field, or choose **Whole field, for HL7 v2** in the field list, and the value gets the form that HL7 v2 has for it:

| FHIR field | HL7 v2 | Result |
| --- | --- | --- |
| `interpretation`, high | OBX-8 | `H` |
| `referenceRange` from 70 to 99 | OBX-7 | `70-99` |
| `referenceRange` with one end | OBX-7 | `>60` or `<5` |
| `status`, amended or corrected | OBX-11 | `C` |
| `extension[us-core-race]` | PID-10 | `2106-3^White^CDCREC` |
| `class`, an observation stay | PV1-2 | `O` |
| `participant/type`, the attending doctor | ROL-3 | `AT^attender^HL70443` |

- **A range with one end** has the form that HL7 v2 defines for it: `>60` for a lower limit of 60, `<5` for an upper limit of 5. In FHIR, the limit itself is part of the range, so a result of exactly 60 is in it. HL7 v2 has no form that says so.
- **The unit of a reference range** is left out when it is the unit of the result, because OBX-6 has it. Another unit stays: `3.9-5.5 mmol/L`.
- **A status that is unknown** leaves the field empty, because HL7 v2 has no code for it.

Many HL7 v2 fields and components take one part of a FHIR field: a family name, a code, an amount, or one of two dates. A drop picks the part by the data type of the HL7 v2 field, and the path shows which part it is, so you can change it:

| FHIR field | Dropped on | Path | Result |
| --- | --- | --- | --- |
| `name` | PID-5.1 | `name/family` | `Miller` |
| `telecom[phone]` | PID-13.2 | `telecom[phone]/use/$hl7` | `PRN` |
| `code` | OBX-3 | `code/$hl7` | `8867-4^Heart rate^LN` |
| `code` | OBX-3.1 | `code/coding/code` | `8867-4` |
| `code` | OBX-3.3 | `code/coding/system/$hl7` | `LN` |
| `valueQuantity` | OBX-5 | `valueQuantity/$hl7` | `72` |
| `period`, of a visit | PV1-44 | `period/start/$hl7` | `20260105083000-0500` |
| `period`, of a visit | PV1-45 | `period/end/$hl7` | `20260107140000-0500` |
| `identifier[MR]` | PID-3 | `identifier[MR]/$hl7` | `12345^^^&http://hospital.example.org/mrn&URI^MR` |
| `identifier[SS]` | PID-19 | `identifier[SS]/value` | `444-22-2222` |
| `identifier`, of an order | ORC-2 | `identifier/$hl7` | `1234^EHR^2.16.840.1.113883.19.5^ISO` |
| `relationship`, wife | NK1-3 | `relationship/$hl7` | `SPO^wife^HL70063` |
| `dosageInstruction/timing`, every 8 hours | TQ1-3 | `dosageInstruction/timing/$hl7` | `Q8H` |
| `performer`, of an immunization | RXA-10 | `performer/actor` | the name of the person |

In a message template, two kinds of drops fill the whole HL7 v2 field, wherever in it you let go. The mark shows this while you drag:

- **A whole name, address, phone number, ID, or code** on a field that already has a value. `name` on `Smith` in `Smith^John^A` replaces all of `Smith^John^A`, so no part of the example stays beside the new value. A single part, such as the family name, goes to the part under the pointer.
- **A link to a person**, such as the attending doctor of a visit, on a field for a person, such as PV1-7. The field gets the person's number, last name, and first name from the linked record, if that record is in the message.

To drop at the exact character under the pointer, hold Ctrl.

### Codes

Codes are converted the way HL7's own guide from v2 to FHIR says. A few things to know:

- **A code without a counterpart stays as it is.** If a system sends `X` in PID-8, the FHIR message has `X` too, and [the check](checking.md) reports it. Use a data table to turn a hospital's own codes into the codes of FHIR.
- **An identifier needs a system.** From `12345^^^HOSP^MR` the patient's identifier gets the type, the value, and the name HOSP, but no system, because HOSP is not an address or an OID. Write the system into the message yourself, such as `http://hospital.example.org/mrn`. The owner of the FHIR server can tell you which one they use. If the HL7 v2 field names a system as well, as PID-3 in the table above does, that one is used. To keep the one in the message, map only the number: PID-3.1 to `identifier[MR]/value`, or ORC-2.1 to `identifier/value`.
- **Marital status.** `A` means separated in HL7 v2 and annulled in FHIR. A value that comes straight from an HL7 v2 field is read as HL7 v2, and one from a data table as FHIR. From a variable, a CSV file, or a script, only the letters that mean the same in both become a code: S, M, D, W, and I. Send words for the others, such as `Legally Separated`, or use a data table. A letter that could mean two things is kept as text.
- **Relationship.** A letter in NK1-3 is kept as text, because hospitals have their own tables for it. NK1-7 uses a table that FHIR uses as well, and becomes a code.

### Dates and times

- FHIR requires a time zone with every time, and HL7 v2 times seldom have one. Integration Soup adds the one that you choose under **Time Zone** in the activity, or the time zone of the server.
- A time that comes with a time zone keeps it: `20260105083000-0800` becomes `2026-01-05T08:30:00-08:00`.
- A date with slashes, such as `1/31/1980`, is read in the format of the server's region. If your sender uses another format, set a date format in the binding.
- A value that is not a date stays as it is, and the check reports it.

## Repeat a part of the message

To make a record for each result, use **For each** with a part of the FHIR message as its target:

1. Keep one entry with one Observation in the message as the pattern.
2. Add a **For each** over OBX, and set its target to that entry.
3. Map the fields inside the loop.

Each pass adds one entry, and a message without an OBX has none. With loops inside loops, each record refers to what its own pass made: the results of the second order refer to the second order.

## In JavaScript and C\#

A script reads and writes the same paths. A FHIR message is `CurrentJson`, or `ReceivedJson` for the message that the integration received:

```js
SetVariable("mrn", ReceivedJson.GetValueAtPath("Patient/identifier[MR]/value"));
CurrentJson.SetValueAtPath("Patient/birthDate", "19800131");
```

The date is written as `1980-01-31`, just as it is by a mapping.

For how long a script may run and how much it may read, see [JavaScript limits](../reference/javascript-limits.md).

## Whose codes are in the lists

Integration Soup comes with FHIR's code lists, so it needs no internet access to check a code or to find it by its name. A few of these codes belong to others:

- **SNOMED CT.** The SNOMED International IPS Terminology is distributed by International Health Terminology Standards Development Organisation, trading as SNOMED International, and is subject to the terms of the [Creative Commons Attribution 4.0 International Public License](https://creativecommons.org/licenses/by/4.0/). For more information, see [SNOMED International's page about it](https://www.snomed.org/snomed-ct/Other-SNOMED-products/international-patient-summary-terminology). Integration Soup holds a part of that free set. SNOMED International does not endorse Integration Soup. "SNOMED" and "SNOMED CT" are registered trademarks of SNOMED International.
- **LOINC.** This material contains content from [LOINC](http://loinc.org). LOINC is copyright © Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the [LOINC license](http://loinc.org/license). LOINC® is a registered United States trademark of Regenstrief Institute, Inc.

## See also

- [FHIR in Integration Soup](index.md)
- [Check FHIR messages](checking.md)
- [Paths](../paths.md)
- [FHIR Sender](../sender-activities/fhir-sender.md)
