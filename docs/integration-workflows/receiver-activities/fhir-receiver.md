# FHIR Receiver

With a FHIR Receiver your integration is a FHIR R4 server for others. They send it records, or ask for some, with the same calls as with any FHIR server. The integration decides what happens with them. It can send them to a laboratory system as HL7 v2, write them to a database, or pass them on to another FHIR server.

The FHIR Receiver needs Integration Soup version 5, beta update 4 or later.

## Example: results from FHIR to HL7 v2

A partner sends laboratory results as FHIR. Your laboratory system wants HL7 v2.

1. Create an integration with a **FHIR Receiver**. Enter a **Service Name**, such as `fhir/results`. The form shows the address that you give to your partner.
2. Under **What Others May Do**, choose **Create records** and **Send bundles**, and enter `Patient` and `Observation` as **Kinds of Record**.
3. Give it one of your partner's messages as its sample.
4. Add an **MLLP Sender** with an ORU^R01 template, and map the fields: `Patient/name` to PID-5, `Patient/birthDate` to PID-7, and so on. For the results, add a **For each** over `entry[Observation]`. See [FHIR fields and codes](../fhir/fields-and-codes.md).
5. Run **Trace**, and start the integration.
6. Open the address with `/metadata` at its end in a browser. It shows what your server offers, in the form that FHIR defines.

## Where it listens

| Field | What it means |
| --- | --- |
| **Service Name** | The part of the address that belongs to this integration, such as `fhir/results` |
| **Listen On** | **A port of its own**, such as 8080, or **This server's port**, which is the one of the Integration Soup console with its certificate |
| **Public Address** | The address that others use, if it is another one, because there is a proxy in front of the server. The answers use it, such as in the address of a new record. |

On Linux and in Docker, HTTPS is available on the server's port. A receiver with HTTPS on a port of its own does not start there, and says so.

## Who may call

| Choice | What it means |
| --- | --- |
| **Anyone who can reach it** | For a test, or for a network where only the right systems can reach the server |
| **Those with the user name and password** | Basic authentication |
| **Those with an access token (OAuth 2.0, SMART)** | Your partner signs in to a sign-in server that you trust, such as Microsoft Entra ID, Okta, or Keycloak, and sends the token that they got there. |

Use HTTPS with the last two. Otherwise others on the network can read the password or the token.

For access tokens:

| Field | What to enter |
| --- | --- |
| **Token Issuer** | The address of the sign-in server, exactly as in its tokens (`iss`) |
| **Token Audience** | Who the tokens are for (`aud`), most often the address of your FHIR Receiver |
| **Key Set Address** | Where the public keys of the sign-in server are. If it is empty, the issuer says where. |
| **Required Scope** | A scope that each token needs. If it is empty, the SMART scopes of the token decide. |

Without a **Required Scope**, a token allows what its SMART scopes for systems say: `system/Patient.c` to create patients, `system/Observation.rs` to read and search results, or `system/Patient.write` in the names of version 1. In a bundle, each entry needs its own. When someone searches, the records that the token does not cover are left out of the answer, and the answer says so.

## What others may do

Choose the **Actions**, and the **Kinds of Record** for which they are offered. No kinds means all of them.

| Action | The call |
| --- | --- |
| **Create records** | `POST /Patient` |
| **Update records** | `PUT /Patient/123` |
| **Change fields (patch)** | `PATCH /Patient/123` |
| **Delete records** | `DELETE /Patient/123` |
| **Read records** | `GET /Patient/123` |
| **Search** | `GET /Patient?identifier=...` |
| **Send bundles** | `POST` to the address itself |
| **Run operations** | `POST /Patient/$match` |

What is not offered is refused, and the integration does not run for it. That is also true for the entries of a bundle: if one of them is not allowed, nothing of the bundle is taken. `/metadata` lists what is offered.

Each call is one message of the integration, also when it is a bundle. It can have up to 30 MB.

## Check each message

See [Check FHIR messages](../fhir/checking.md). The message log has each refused message, with the reason.

## The answer

Under **Response** you choose what the caller hears:

| Choice | When to use it |
| --- | --- |
| **FHIR's own answer** | Others send you records. The answer is the one that FHIR defines. |
| **My own answer** | You make the answer with a template and a transformer. |
| **Response from** an activity | The answer of a FHIR Sender, or of another activity, goes back to the caller. |

Reading and searching need one of the last two, because only the integration knows the records. For a search, your answer can be one record, a bundle, or nothing, and the caller gets a bundle.

With FHIR's own answer:

| What happened | Status |
| --- | --- |
| A record was created | 201, with its address |
| A record was updated or changed | 200 |
| A record was deleted | 204 |
| A bundle was taken | 200, with a status for each entry |
| The integration failed | 500, with the number of the message in your log |
| The integration did not finish within two minutes | 504. The integration goes on with the message. |

If the record went on to a FHIR server, and that server refused it, the caller hears why in the words of that server.

The FHIR Receiver answers these by itself, and the integration does not run:

| Status | When |
| --- | --- |
| 400 | The message cannot be read, or its structure is wrong, such as an unknown field |
| 401 | The user name, the password, or the access token is missing or wrong |
| 403 | The access token does not allow this |
| 404, 405 | The kind of record or the action is not offered |
| 406, 415 | The format is another one than FHIR's JSON or XML |
| 413 | The message is larger than 30 MB |
| 422 | The check found another error, such as a wrong code or a missing required field. Or an entry of a bundle cannot be done, so nothing of the bundle is taken. |
| 503 | The integration is busy or has just stopped. The header `Retry-After` says when to try again. |

Each refusal has a body that says why, in the form that FHIR defines for it (`OperationOutcome`).

### The ID of a new record

When a [FHIR Sender](../sender-activities/fhir-sender.md) sends the record on, the caller hears the ID that it got on that server. If the integration writes several records of the same kind, it may not be certain which of them is the one that came in. The answer has no ID then, and the log says so. Do one of these:

- Choose the response of the activity that sends the record on.
- Set the variable `FhirId` after the last FHIR Sender.

To answer with a status of your own, set the variable `FhirResponseStatus`, such as 409.

## Variables

| Variable | What it holds |
| --- | --- |
| `FhirAction` | What the caller wants, such as create or search |
| `FhirRecordType` | The kind of record, such as Patient |
| `FhirId`, `FhirVersionId` | The ID and the version in the address of the call |
| `FhirSearch` | What the caller searches by |
| `FhirOperation` | The operation that the caller runs |
| `FhirRemovedFields` | The fields that a patch takes away |
| `FhirProblems` | What the check found, if the message is taken all the same |
| `HttpMethod`, `ClientIP` | The method of the call, and the address of the caller |

When others read, search, or delete, they send no record. The message of the integration is a `Parameters` record then, with what they asked for:

| Path | Value |
| --- | --- |
| `parameter[family]/value` | The family name that the caller searches for |
| `parameter[_id]/value` | The ID of the record that the caller reads or deletes |

## In the integration file

The FHIR Receiver has the fields of the [HTTP Receiver](http-receiver.md), and these:

```json
{
  "$type": "HL7Soup.Functions.Settings.Receivers.FhirHttpReceiverSetting, HL7SoupWorkflow",
  "Name": "Results from our partner",
  "MessageType": 3,
  "ServiceName": "fhir/results",
  "Actions": 65,
  "RecordTypes": [ "Patient", "Observation" ],
  "Check": 0,
  "AcceptWithProblems": false
}
```

| Field | Values |
| --- | --- |
| `Actions` | The sum of `1` create, `2` update, `4` change fields, `8` delete, `16` read, `32` search, `64` bundles, `128` operations. `67` unless changed. |
| `RecordTypes` | A list. Empty is all kinds. |
| `Check` | `0` structure, values and codes, `1` US Core as well, `2` HL7's full rules, `3` nothing |
| `AcceptWithProblems` | `true` takes a message with errors all the same |
| `PublicAddress` | The address that others use, if it is another one |
| `RequireAccessToken` | `true` asks for an access token |
| `TokenIssuer`, `TokenAudience`, `TokenKeySetAddress`, `RequiredScope` | As in the form |
| `ReturnCustomResponse` | `false` is FHIR's own answer |

## See also

- [FHIR in Integration Soup](../fhir/index.md)
- [FHIR fields and codes](../fhir/fields-and-codes.md)
- [Check FHIR messages](../fhir/checking.md)
- [FHIR Sender](../sender-activities/fhir-sender.md)
- [HTTP Receiver](http-receiver.md)
