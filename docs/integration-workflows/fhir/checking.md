# Check FHIR messages

Integration Soup can check a FHIR message before a [FHIR Sender](../sender-activities/fhir-sender.md) sends it, and when a [FHIR Receiver](../receiver-activities/fhir-receiver.md) gets one. Both have the same choices, under **Check First** in the sender and **Check Each Message** in the receiver:

| Choice | What is checked |
| --- | --- |
| **FHIR structure, values and codes** | The names of fields, lists and single values, dates and numbers, the codes that FHIR has a fixed list for, required fields, references inside the message, and the rules for bundles. A record that names a US Core profile is checked against it. |
| **US Core as well** | The same, and what US Core 6.1.0 asks for, such as an identifier, a name, and a gender for each patient. |
| **HL7's full rules** | All rules of FHIR R4, and those of the profiles that a record names, of US Core and of other guides. |
| **Nothing** | Nothing. |

A new activity starts with the first choice. It takes a few milliseconds, and the designer shows its results while you type.

None of them needs internet access. Codes that belong to large lists, such as SNOMED CT, LOINC, and RxNorm, are not looked up in those lists.

## What you see

Each problem says where it is and what to do:

| Field | Problem |
| --- | --- |
| `nam` | Patient has no field 'nam'. Did you mean name? |
| `birthDate` | '31.01.1980' is not a date, such as 1985-04-12. |
| `name` | name is a list in FHIR, also when there is one item. Put [ ] around it. |

In the designer the problems are listed below the message. Select one to go to its line. A field that a transformer fills in is not reported as missing.

There are errors and warnings. A warning never stops a message. You get one, for example, when a doctor or a relative inside another record (`contained`) lacks something that US Core asks for, because US Core does not ask for it in every place.

## When a message has errors

You choose what happens under **If It Has Errors**:

| Activity | Choice | What happens |
| --- | --- | --- |
| FHIR Sender | **Do not send it** | The activity fails, and the message log says why. Nothing goes to the server. |
| | **Send it all the same** | The message goes out. The problems are in the variable `FhirProblems`. |
| FHIR Receiver | **Refuse it and say why** | The caller gets the list of problems, with the status 422, or 400 if the structure is wrong. The integration does not run for this message. The message log has the message and the reason. |
| | **Take it all the same** | The integration runs. The problems are in the variable `FhirProblems`. |
| HTTP Receiver with the message type FHIR | No choice | It makes the first check in the list above. It refuses a message with errors and says why, as the FHIR Receiver does. |

## HL7's full rules

The full rules run on the server: when the integration runs, and in a trial run there. While you type you see the quick check.

They take longer than the quick check, mostly well under a second for a record. A check that takes more than a minute is stopped, and the message counts as one with errors.

### Add another implementation guide

US Core 6.1.0 is part of the product. For another guide, or a newer US Core:

1. Download the package of the guide for FHIR R4. It is a file that ends in `.tgz`, and guides offer it on their **Downloads** page.
2. Put the file into the folder `FhirPackages` on the server that runs the integration. Create the folder if it is not there:

    | Server | Folder |
    | --- | --- |
    | Windows | `C:\ProgramData\Popokey\FhirPackages` |
    | Linux | `/Popokey/FhirPackages`, readable for the user `hl7soup-host` |

3. Add the packages that this guide depends on, too.

The files count within half a minute, without a restart. A package that cannot be read, or that is for another version of FHIR, is skipped, and the log says so. If you put a newer US Core there, it replaces the one in the product.

A record is checked against the profiles that it names in `meta.profile`. If a profile is not on the server, the record is checked against the other rules, and a warning names the profile.

## See also

- [FHIR in Integration Soup](index.md)
- [FHIR fields and codes](fields-and-codes.md)
- [FHIR Sender](../sender-activities/fhir-sender.md)
- [FHIR Receiver](../receiver-activities/fhir-receiver.md)
