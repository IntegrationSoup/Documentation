# Anonymize HL7

The Anonymize HL7 Extension Library adds the **Anonymize HL7** activity to Integration Soup.

It takes an HL7 message and returns the same message with patient-identifying fields replaced, using the same anonymizer and replacement rules as HL7 Soup. Use it to make realistic test data from live traffic, or to send messages to a test system, vendor or analytics store without real patient details.

## Download

- [IntegrationSoup.AnonymizeHl7Activities.msi](https://www.integrationsoup.com/downloads/CustomActivities/IntegrationSoup.AnonymizeHl7Activities.msi)
- [Website tutorial page](https://www.integrationsoup.com/ExtensionLibraries/AnonymizeHl7.html)

## Prerequisites

- Integration Soup or Integration Host on Windows
- Microsoft .NET Framework 4.8 or later
- [Microsoft .NET 10 Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) for the version 5 runner; the installer reports it if it is missing
- The product's replacement data tables in `C:\ProgramData\Popokey\DataTables`, readable by the Integration Soup service account. They are created when the product has been run; an unreadable data table fails the step rather than letting the original message through.

The activity uses the anonymizer of the Integration Soup installation it runs in. The installer does not include its own copy of the anonymizer or the product runtime, and it keeps no separate algorithm or replacement data of its own.

## Using it in a workflow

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

## What it does not do

The anonymizer replaces the fields its rules cover. Fields the rules do not cover, such as free text in NTE or OBX segments and custom Z segments, can still hold identifying details. Check the output against the requirements of your intended use. The activity does not guarantee complete de-identification under HIPAA or any other standard.

## Runner behavior

The activity DLL stays lightweight and sends synchronous requests to a persistent out-of-process runner. One request is processed at a time, and each workflow caller waits for its own message. Version 4 uses the .NET Framework runner in `Custom Libraries\AnonymizeHl7Runner` under Integration Host Server; version 5 uses the registered .NET 10 runner. Both exit when the host process exits.

## Typical uses

- Building realistic test message sets from production traffic
- Feeding a test or training system with live-shaped messages
- Sharing sample messages with a vendor when troubleshooting an interface
