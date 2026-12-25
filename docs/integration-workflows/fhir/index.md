# FHIR in Integration Soup

Integration Soup reads, writes, sends, and receives FHIR R4, in JSON and in XML. FHIR is a message type of its own, beside HL7, JSON, XML, and CSV, and two activities exchange records with other FHIR systems:

| You want to | Use |
| --- | --- |
| Create, update, read, or search records on a FHIR server, such as an EHR | [FHIR Sender](../sender-activities/fhir-sender.md) |
| Let other systems send you records, or ask you for them, the way they do with any FHIR server | [FHIR Receiver](../receiver-activities/fhir-receiver.md) |
| Read or write FHIR in a file, a database, or any other activity | The message type **FHIR** |

FHIR support is part of Integration Soup version 5, from beta update 4 on. It is built in, so there is no extension library to install, and your messages never leave your server to be converted or checked.

## What the FHIR type does that JSON does not

You can send FHIR as plain JSON with an [HTTP Sender](../sender-activities/http-sender.md). When you choose the type **FHIR**, Integration Soup also knows what the fields mean:

| | What it does |
| --- | --- |
| **Field names** | The field list describes each field and shows its HL7 v2 counterpart. You see "Medical record number (MR)" and PID-3, not just `identifier[1]`. |
| **Items by their meaning** | `identifier[MR]/value` is the medical record number, wherever it is in the list. See [FHIR fields and codes](fields-and-codes.md). |
| **Conversions** | `19800131` from PID-7 becomes `1980-01-31`, and `F` from PID-8 becomes `female`. It works in the other direction too. Dates, codes, and numbers need no formatter. |
| **Values kept as written** | A result of `13.50` stays `13.50`. |
| **Empty values** | A field that gets no value is left out, because FHIR has no empty values. |
| **JSON and XML** | The same paths read and write both, and a FHIR Sender can send either one. |
| **Checking** | A message can be checked before it is sent and when it comes in. See [Check FHIR messages](checking.md). |

## Example: send HL7 v2 admissions to a FHIR server

This integration takes admissions (ADT^A01) from a hospital system and keeps the patient and the visit up to date on a FHIR server.

1. Create an integration with an **MLLP Receiver**, and give it one of your ADT^A01 messages as its sample.
2. Add a **FHIR Sender**. Fill in the **FHIR Address** of the server, such as `https://fhir.example.org/r4`, choose the **Sign-In**, and press **Test**. The test changes nothing on the server. For SMART, see [Sign in with SMART](smart-sign-in.md).
3. Choose the sample **FHIR Admission (bundle)** for the message of the FHIR Sender. It has a patient and a visit, and the **Action** changes to **Send a bundle**.
4. Set **Records Already There** to **Update them**. The next message about the same patient then updates that patient instead of adding another one.
5. Drag the fields of the HL7 message onto the FHIR message: PID-3.1 onto the value of the medical record number, PID-5.1 onto the family name, PID-7 onto the birth date, and so on.
6. Go through what is left of the sample. A value that you do not map is sent as it is, for every patient. Map it, or remove it.
7. Run **Trace**. It shows the address of the request and the message with its values, and it sends nothing.
8. Start the integration.

!!! note
    A patient is looked up by an identifier that has both a **system** and a **value**. The system says whose number it is, and the owner of the FHIR server can tell you which one they use. A patient whose number has no system is refused, because another hospital could use the same number for somebody else.

## Where it runs

| | Windows | Linux and Docker |
| --- | --- | --- |
| FHIR Sender | Yes | Yes |
| FHIR Receiver on the server's port | Yes | Yes |
| FHIR Receiver on a port of its own | HTTP and HTTPS | HTTP only. For HTTPS, use the server's port. |
| Both checks, without internet access | Yes | Yes |

## Versions of FHIR

Integration Soup works with FHIR R4 (4.0.1) and US Core 6.1.0. The **Test** button of the FHIR Sender shows which version a server uses. Some fields have different names in other versions. If the check reports fields that the server needs, choose **Nothing** under **Check First**.

## See also

- [FHIR fields and codes](fields-and-codes.md)
- [Check FHIR messages](checking.md)
- [Sign in with SMART](smart-sign-in.md)
- [FHIR Sender](../sender-activities/fhir-sender.md)
- [FHIR Receiver](../receiver-activities/fhir-receiver.md)
