# Anonymize HL7

The Anonymize HL7 Extension Library adds the **Anonymize HL7** activity to Integration Soup.

It takes an HL7 message and returns the same message with the names, numbers, addresses, telephone numbers and birth dates of the patient and other people replaced by invented ones, using the same anonymizer and replacement rules as HL7 Soup. Use it to make realistic test data from live traffic.

The activity cannot find every identifying detail, for example in free text. Look each message over, then share it. [What it does not replace](#what-it-does-not-replace) lists what to look for.

## Download

- [IntegrationSoup.AnonymizeHl7Activities.msi](https://www.integrationsoup.com/downloads/CustomActivities/IntegrationSoup.AnonymizeHl7Activities.msi)
- [Website tutorial page](https://www.integrationsoup.com/ExtensionLibraries/AnonymizeHl7.html)

## Prerequisites

- Integration Soup version 5 on Windows. In version 4, and in a version 5 beta that is too old for it, the step fails with a message that says so, and no message is returned. Install the [current beta](https://www.integrationsoup.com/v5-beta.html) over the older one.
- Microsoft .NET Framework 4.8 or later
- [Microsoft .NET 10 Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0); the installer reports it if it is missing
- The product's replacement data tables in `C:\ProgramData\Popokey\DataTables`, readable by the Integration Soup service account. They are created when the product has been run; an unreadable data table fails the step rather than letting the original message through.

The activity uses the anonymizer of the Integration Soup installation it runs in. The installer does not include its own copy of the anonymizer or the product runtime, and it keeps no separate algorithm or replacement data of its own.

## Using it in an integration

1. Install the MSI on the Integration Soup server.
2. Restart the Integration Soup service if it is not restarted automatically.
3. Add **Anonymize HL7** after the step that produces the HL7 message.
4. In the activity message template, use **Insert Activity Message** to bring in the HL7 message from the receiver or earlier activity.
5. Use the activity's response message in the next step, for example a File Writer, TCP sender or database step.

The activity has no parameters.

## Activity message

An HL7 message that begins with an MSH segment.

## Response message

The anonymized HL7 message.

## How replacements work

The activity applies the product's existing replacement rules and data tables, including any replacements you have configured. As in HL7 Soup, the data-table rows used for replacements move on after each message, and that position lasts while the Integration Soup service is running.

MSH-8 of every anonymized message is set to `HL7SoupAnon`, so you can recognize one later.

## What it does not replace

The anonymizer replaces the fields its rules cover. These stay as they were:

- free text, such as NTE-3 and the results in OBX-5
- custom Z segments
- dates of messages, visits, orders and results
- the ID numbers of doctors and other staff (their names are replaced)
- the order numbers and the message control ID
- facilities, locations, and the names and IDs of insurance companies
- the patient's county code (PID-12)

Look over the output, and check it against the requirements of your intended use. The activity does not guarantee complete de-identification under HIPAA or any other standard.

## Runner behavior

The activity DLL stays lightweight and sends synchronous requests to a persistent out-of-process runner. One request is processed at a time, and each integration that calls it waits for its own message. The runner exits when the host process exits.

## Typical uses

- Building realistic test message sets from production traffic
- Feeding a test or training system with live-shaped messages
- Preparing sample messages for a vendor when troubleshooting an interface, to look over before you send them
