# FHIR Sender

The FHIR Sender creates, updates, reads, and searches records on a FHIR R4 server, such as an EHR. You choose what to do, and it builds the request the way FHIR defines it: the address, the method, the headers, and the message in JSON or XML.

The FHIR Sender needs Integration Soup version 5, beta update 4 or later. For a first example from start to end, see [FHIR in Integration Soup](../fhir/index.md).

## Connect to the server

| Field | What to enter |
| --- | --- |
| **FHIR Address** | The base address of the server, such as `https://fhir.example.org/r4`. The kind of record is not part of it. |
| **Sign-In** | **None**, **SMART (signed key)**, **Client secret (OAuth 2.0)**, or **User name and password**. See [Sign in to a FHIR server with SMART](../fhir/smart-sign-in.md). |

**Test** signs in, reads what the server says about itself, and tells you whether the server offers what this activity does. It changes nothing on the server.

If the server is busy and says so, the FHIR Sender waits and tries again, for five minutes at most.

## Choose what to do

| Action | What it does |
| --- | --- |
| **Create or update a record** | Updates the record if the server has it, and creates it if not. Send the same patient twice, and there is one patient. |
| **Create a record** | Adds a record. With **Only if the server does not have it**, nothing is added when the server has it already. |
| **Update a record** | Replaces a record, by its ID. With **Only if nobody changed it in the meantime**, the server refuses if the record has another version than the one in `meta/versionId` of the message. |
| **Change fields of a record (patch)** | Changes the fields that are in the message, and leaves the rest of the record alone. A field with a list, such as `telecom`, is replaced as a whole. |
| **Delete a record** | Deletes a record. |
| **Read a record** | Gets a record by its ID. |
| **Search** | Finds records. |
| **Send a bundle** | Sends several records in one request. |
| **Run an operation** | Runs an operation of the server, such as `$everything` for all that is known about a patient. |

The form shows only the fields that the action uses. **Trace** shows the whole request, with its address, and sends nothing.

## Choose the record

| Action | How the server finds the record |
| --- | --- |
| **Create or update a record**, **Change fields of a record**, **Delete a record** | By the **Record ID**, or by the rows under **Find It By**. If you give neither, the FHIR Sender takes the identifier or the ID from the message. |
| **Update a record** | By the **Record ID**, or the ID in the message. |
| **Read a record** | By the **Record ID**. |

A **Record ID** can be `123`, `Patient/123`, or the whole address of the record.

HL7 v2 messages do not have the ID that a FHIR server gave to a patient, but they have the patient's number. So the usual choice is **Create or update a record**, with the number in the message as an identifier that has a system and a value. A patient with several identifiers is found by the medical record number. An account, visit, or insurance number is used only when there is no other.

To find a record by something else, add a row under **Find It By**:

| Name | Value |
| --- | --- |
| `identifier` | `http://hospital.example.org/visits|${VisitNumber}` |

!!! warning
    When a value to find the record by is empty, the FHIR Sender stops with an error and changes nothing. Otherwise the server could find, and change, somebody else's record.

**Delete a record** can delete more than one: some servers delete every record that the rows under **Find It By** find. **Test** tells you whether yours does.

### When the server cannot find the record by itself

Some EHRs, Epic's for example, update a record only by the ID that they gave to it. **Test** tells you, or says that the server leaves it open. Use three FHIR Senders then:

1. **Search** for the record, for example by `identifier` with the value `http://hospital.example.org/mrn|${PatientNumber}`.
2. **Create a record**, with a filter that lets the message through when `FhirTotal` is `0`.
3. **Update a record**, with a filter for `1`. Bind the **Record ID** to `entry[Patient]/resource/id` of the answer to the search.

If the search finds several records, neither of the two runs, and no record is changed by mistake.

### Write search values

The rows for **Find It By** and **Search** use the search of FHIR. Choose a name from the list, which has the ones that FHIR defines for that kind of record.

- In a value that you type, you can use FHIR's search syntax: `system|code` for a code of one system, `a,b` for any of several values, `ge2026-01-01` for dates from that day on.
- A value from a variable or a field is taken as plain text. A comma in a name stays a comma.
- To look for any of several values from a message, use a path with `[all]`, or a variable with a JSON list, such as `["123", "456"]`.
- HL7 v2 dates are converted. `19800131` from PID-7 is looked for as `1980-01-31`.

The FHIR Sender asks the server to refuse a search name that it does not know. Otherwise many servers ignore the name, and find too many records. If you add a `Prefer` header of your own, it takes the place of that request.

## Send a bundle

A bundle holds several records, such as a patient, a visit, and the results. As a **transaction**, the server takes all of them or none.

**Records Already There** says what happens with the records that the server has:

| Choice | What happens |
| --- | --- |
| **Update them** | The record is updated. |
| **Leave them as they are** | The record on the server stays as it is, and the other records of the bundle refer to it. |
| **As the bundle says** | Each entry of the message has its own `request`, and it goes out as it is. |

With the first two, each record is found by its identifier, and a patient with several identifiers by the medical record number. A patient without an identifier that has a system is refused, because the server would add the same person again with every message.

A record without an identifier is added each time. Allergies and diagnoses from HL7 v2 have none. To update them instead, write into the entry how the record is found:

```json
{
  "resource": { "resourceType": "AllergyIntolerance" },
  "request": {
    "method": "PUT",
    "url": "AllergyIntolerance?patient:Patient.identifier=http://hospital.example.org/mrn|12345&code=http://snomed.info/sct|91936005"
  }
}
```

Write `patient:Patient.identifier`, with the kind of record in the name. Some servers, such as Microsoft's, refuse `patient.identifier`.

If the message is a bundle of the type `message`, it goes to the server's `$process-message`.

## Search

Choose the **Kind of Record**, and add rows under **Search By**. The answer is a bundle with the records that were found. All pages are fetched and joined into one bundle, up to the number in **Most Records**, which is 1,000 unless you change it.

To do something for each record that was found, add a **For each** over `entry[Patient]` of the answer.

## Run an operation

Enter the name of the operation, such as `$everything`, `$match`, or `$lookup`. The **Kind of Record** and the **Record ID** say what it is for. Give its parameters as rows under **Parameters**, or as a `Parameters` record in the message. With a message it is sent as a POST, and without one as a GET. If the answer has several pages, as that of `$everything` can, all of them are fetched.

## Check the message first

See [Check FHIR messages](../fhir/checking.md). **Time Zone** is the zone for times that come without one, as most HL7 v2 times do.

## Use the answer

The answer of the server is the response of the activity, and later activities can use its fields. These variables are there, too:

| Variable | What it holds |
| --- | --- |
| `FhirStatus` | The status, such as 201 |
| `FhirId` | The ID of the record on the server |
| `FhirRecordType` | The kind of record, such as Patient |
| `FhirVersionId` | The version of the record on the server |
| `FhirLocation` | The address of the record |
| `FhirTotal` | How many records a search found. If the server does not say it, they are counted. |
| `FhirOutcome` | What the server said about the message |
| `FhirProblems` | What the check found |

### When the server refuses

The activity fails, and the error says why in the server's own words. If the integration answers an HL7 v2 sender, the reply has the reason as well.

With **Go on if the server does not have it**, a record that is not there is not an error. `FhirStatus` is 404 then, or 410 if the record was deleted, and a filter can look at it.

## In the integration file

The FHIR Sender has the fields of the [HTTP Sender](http-sender.md), and these:

```json
{
  "$type": "HL7Soup.Functions.Settings.Senders.FhirHttpSenderSetting, HL7SoupWorkflow",
  "Name": "Keep the patient up to date",
  "MessageType": 3,
  "Server": "https://fhir.example.org/r4",
  "Action": 3,
  "RecordType": "",
  "RecordId": "",
  "SearchParameters": [],
  "Check": 0,
  "SendWithProblems": false
}
```

| Field | Values |
| --- | --- |
| `MessageType` | `3` (FHIR) |
| `MessageTypeOptions` | The time zone. See [MessageTypeOptions](../reference/message-type-options.md). |
| `Action` | `0` send a bundle, `1` create, `2` update, `3` create or update, `4` change fields, `5` delete, `6` read, `7` search, `8` run an operation |
| `RecordType`, `RecordId` | The kind of record and its ID. Empty takes them from the message. |
| `SearchParameters` | The rows of **Find It By**, **Search By**, and **Parameters**. They have the form of `Headers`. |
| `ExistingRecords` | `0` as the bundle says, `1` update them, `2` leave them as they are |
| `OnlyIfMissing`, `OnlyIfUnchanged`, `ContinueWhenNotFound` | The three choices with the same meaning in the form |
| `OperationName` | Such as `$everything` |
| `MaximumRecords` | `1000` unless changed. `0` is no limit. |
| `Format` | `0` JSON, `1` XML |
| `Check` | `0` structure, values and codes, `1` US Core as well, `2` HL7's full rules, `3` nothing |
| `SendWithProblems` | `true` sends a message with errors all the same |
| `WaitWhenBusySeconds` | `300` unless changed |

For the sign-in, see `AuthenticationMode` and `OAuthSettings` of the [HTTP Sender](http-sender.md). An empty `TokenEndpoint` is found from the FHIR server, and an empty `Scope` is worked out from the action.

## See also

- [FHIR in Integration Soup](../fhir/index.md)
- [FHIR fields and codes](../fhir/fields-and-codes.md)
- [Sign in to a FHIR server with SMART](../fhir/smart-sign-in.md)
- [Check FHIR messages](../fhir/checking.md)
- [HTTP Sender](http-sender.md)
