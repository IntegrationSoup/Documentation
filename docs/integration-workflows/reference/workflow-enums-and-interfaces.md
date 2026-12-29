# Enum and Interface Reference

This page is the canonical reference for shared enum values and interface-level contracts used across sender and receiver JSON.

Use this page for the full numeric mappings. Activity pages should keep local summaries focused on activity-specific behavior.

## Serialization rules

- Integration JSON stores enum values as numeric integers.
- Use numeric values for deterministic JSON authoring and tooling.
- `MessageType` and `FromType` are different contracts and must not be mixed.

## Message and path enums

### `MessageType` and `ResponseMessageType` (activity message object type)

These values describe the message object created/used by the activity.

| Value | Name | Typical usage in integration settings |
|---|---|---|
| `0` | `Unknown` | Placeholder/default in inherited response fields. |
| `1` | `HL7V2` (`HL7`) | HL7 v2 payloads and ACK-driven integrations. |
| `3` | `FHIR` | FHIR R4 payloads in JSON or XML, with FHIR path access. |
| `4` | `XML` | XML payload parsing and XML path access. |
| `5` | `CSV` | CSV row/message payloads. |
| `6` | `SQL` | SQL text in Database Query sender `MessageTemplate`. |
| `11` | `JSON` | JSON payload parsing and JSON path access. |
| `13` | `Text` | Plain text payloads. |
| `14` | `Binary` | Binary/base64-style payload handling. |
| `16` | `DICOM` | DICOM message integrations. |

### `FromType` (binding/value extraction interpretation)

These values describe how a binding expression should be interpreted, not what the message object type is.

| Value | Name | Meaning |
|---|---|---|
| `3` | `FHIR` | FHIR path extraction (for example `Patient/identifier[MR]/value`). |
| `7` | `TextWithVariables` | Literal text with `${Variable}` expansion. |
| `8` | `HL7V2Path` | HL7 path syntax (for example `PID-5.1`). |
| `9` | `XPath` | XML/XPath-style extraction. |
| `10` | `CSVPath` | CSV path/field addressing. |
| `12` | `JSONPath` | JSON path extraction. |

## Direction and response enums

### `FromDirection` (`MessageSourceDirection`)

| Value | Name | Meaning |
|---|---|---|
| `0` | `inbound` | Read from an activity's inbound side. |
| `1` | `outbound` | Read from an activity's outbound/response side. |
| `2` | `variable` | Read from integration/global variable text. |

### `ReponsePriority` (`ReturnResponsePriority`)

| Value | Name | Meaning |
|---|---|---|
| `0` | `UponArrival` | Return as soon as a message is accepted. |
| `1` | `AfterValidation` | Return after validation stage. |
| `2` | `AfterAllProcessing` | Return after activity processing completes. |

## Transport and connection enums

### HTTP sender `Method` (`HttpMethods`)

| Value | Name |
|---|---|
| `0` | `POST` |
| `1` | `GET` |
| `2` | `PUT` |
| `3` | `DELETE` |

### HTTP/Web Service sender `UseProxy` (`ProxySettings`)

| Value | Name | Meaning |
|---|---|---|
| `0` | `UseDefaultProxy` | Use host-default proxy behavior. |
| `1` | `ManualProxy` | Use `ProxyAddress`/credentials fields. |
| `2` | `None` | Disable proxy usage for request client. |

### OAuth `ClientAuthenticationStyle`

| Value | Name | Meaning |
|---|---|---|
| `0` | `BasicAuthenticationHeader` | Client ID and secret in the `Authorization` header. |
| `1` | `RequestBody` | Client ID and secret in the form body. |
| `2` | `SignedKey` | A statement signed with a private key (SMART Backend Services, `private_key_jwt`). |

### MLLP sender/receiver `AuthenticationType`

| Value | Name | Meaning |
|---|---|---|
| `0` | `None` | No client-auth requirement. |
| `1` | `Basic` | Serialized; not meaningfully enforced for MLLP transport. |
| `2` | `Certificate` | Certificate-auth mode (thumbprint-driven). |

## FHIR enums

### FHIR Sender `Action`

| Value | Name | Request |
|---|---|---|
| `0` | `SendBundle` | `POST` to the address of the server |
| `1` | `Create` | `POST /Patient` |
| `2` | `Update` | `PUT /Patient/123` |
| `3` | `CreateOrUpdate` | `PUT /Patient?identifier=...`, or by ID |
| `4` | `Patch` | `PATCH /Patient/123` |
| `5` | `Delete` | `DELETE /Patient/123` |
| `6` | `Read` | `GET /Patient/123` |
| `7` | `Search` | `GET /Patient?...` |
| `8` | `Operation` | `POST` or `GET`, such as `/Patient/123/$everything` |

### FHIR Sender `ExistingRecords`

| Value | Name | Meaning |
|---|---|---|
| `0` | `AsWritten` | Each entry of the bundle says what to do. |
| `1` | `Update` | A record that the server has is updated. |
| `2` | `Leave` | A record that the server has stays as it is. |

### FHIR Receiver `Actions`

The value is the sum of what others may do.

| Value | Name |
|---|---|
| `1` | `Create` |
| `2` | `Update` |
| `4` | `Patch` |
| `8` | `Delete` |
| `16` | `Read` |
| `32` | `Search` |
| `64` | `Bundle` |
| `128` | `Operation` |

### FHIR Sender and FHIR Receiver `Check`

| Value | Name | Meaning |
|---|---|---|
| `0` | `Basic` | FHIR structure, values, and codes. |
| `1` | `UsCore` | The same, and what US Core asks for. |
| `2` | `Full` | HL7's full rules, and the profiles that a record names. |
| `3` | `None` | No check. |

## Database enums

### `DataProvider` (`DataProviders`)

| Value | Name |
|---|---|
| `0` | `SqlClient` |
| `1` | `OracleClient` |
| `2` | `OleDb` |
| `3` | `Odbc` |
| `4` | `SqlClientOld` |
| `5` | `MySql` |
| `6` | `PostgreSql` |
| `7` | `Sqlite` |

## Directory receiver enums

### `ErrorAction` (`ErrorActions`)

| Value | Name | Meaning |
|---|---|---|
| `0` | `StopWorkflow` | Stop the integration on a file error. |
| `1` | `Retry` | Retry file processing. |
| `2` | `MoveToDirectory` | Move errored file to error directory. |
| `3` | `Delete` | Delete errored file. |

### `LineSeperator` (`LineSeperators`)

| Value | Name |
|---|---|
| `0` | `Unspecified` |
| `1` | `cr` |
| `2` | `lf` |
| `3` | `crlf` |
| `4` | `crOrLf` |
| `5` | `lfExceptWithinQuotes` |
| `6` | `crExceptWithinQuotes` |

### `MessageDivisionType` (`TextMessageDivisionType`)

| Value | Name | Meaning |
|---|---|---|
| `0` | `LinePerMessage` | Treat each line as a message. |
| `1` | `DocumentPerMessage` | Treat the full document as one message. |
| `2` | `SplitByCharacters` | Split by configured delimiter character(s). |

## Filter enums

### `Conjunction` (`Conjunctions`)

| Value | Name | Meaning |
|---|---|---|
| `0` | `And` | Combine with logical AND. |
| `1` | `Or` | Combine with logical OR. |

### `StringMessageFilterComparers`

| Value | Name |
|---|---|
| `0` | `Equals` |
| `1` | `Contains` |
| `2` | `StartsWith` |
| `3` | `EndsWith` |
| `4` | `LengthGreaterThan` |
| `5` | `LengthLessThan` |
| `6` | `Empty` |
| `7` | `InMessage` |
| `8` | `InDataTable` |
| `9` | `IsTitleCase` |
| `10` | `IsUpperCase` |
| `11` | `IsLowerCase` |
| `12` | `InList` |

### `DateMessageFilterComparers`

| Value | Name |
|---|---|
| `0` | `Equals` |
| `1` | `GreaterThan` |
| `2` | `LessThan` |
| `3` | `GreaterThanOrEqualTo` |
| `4` | `LessThanOrEqualTo` |
| `5` | `Empty` |
| `6` | `InMessage` |
| `7` | `InvalidDate` |

### `ValidMessageFilterComparers`

| Value | Name |
|---|---|
| `0` | `Valid` |
| `1` | `Invalid` |

## Variable metadata enum

### `VariableType` (for serialized variable-descriptor objects)

| Value | Name |
|---|---|
| `0` | `Workflow` |
| `1` | `System` |
| `2` | `Global` |

## Integrations API interfaces (public code API)

The following interfaces are public in `HL7Soup.Integrations` and are safe to reference as interface contracts in API-oriented docs:

- `IMessage`
- `IHL7Message`
- `IMessageTypeOptions`
- `MessageTypes`

Interface-level guides:

- [IMessage in Integration Soup](../api/imessage.md)
- [IHL7Message Guide](../api/Ihl7message.md)
- [IWorkflowInstance and IActivityInstance Guide](../api/workflowinstance.md)
- [CodeContext Guide](../api/codingcontext.md)

Integration JSON root object guide:

- [WorkflowFile in Integration Soup](../api/workflowfile.md)

Integration JSON shared-object guides:

- [Filter Host (FilterHostSetting)](./filter-host-setting.md)
- [Transformer Setting (TransformerSetting)](./transformer-setting.md)
- [Variable Creator JSON Reference](./variable-creator.md)
- [MessageTypeOptions JSON Reference](./message-type-options.md)

## Authoring pitfalls to avoid

- Do not use `MessageType` values in `FromType` fields.
- Do not assume `ResponseMessageType` controls runtime response conversion for every sender.
- Avoid relying on textual enum names in generated JSON; numeric values are the compatibility contract.
