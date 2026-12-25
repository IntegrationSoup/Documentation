# Integration Soup Paths (Concise)

Paths are how you **locate values inside messages** so you can use them in **variables, transformers, filters, bindings, database parameters, HTTP arguments**, and other workflow settings.

Each **MessageType** has its own path syntax. The most important rule is: **always be explicit about where the data comes from**.

---

## HL7 Paths (HL7 v2.x)

### Syntax
**Format:** `Segment[index]-FieldNumber[repetition].ComponentNumber.SubComponentNumber`

- Segment: `PID`, `OBX`, `PV1`, etc.
- `index` is **1-based** and optional (first occurrence assumed if omitted)
- Field repetition `[repetition]` is optional (first repetition assumed if omitted)
- Component/subcomponent are strongly preferred

### Examples
- `PID-5.1`  
  First component of field 5 in PID

- `OBX[2]-5.2`  
  Second OBX segment, field 5, component 2

- Prefer: `PID-8.1` over `PID-8`  
  Even if there’s only one component, including it is preferred.

### Receiver vs Sender access
- Receiver value:  
  `PID-3.1`
- Sender value:  
  `'Sender Name' PID-3.1`  
  `'Sender ID' PID-3.1`

---

## XML Paths

### Syntax
- Nodes separated by `/`
- Attributes use `@`
- Always include the full path from the root.
- Prefix an XML expression with `xpath:` to use standard .NET XPath instead of the default workflow path syntax.

### Examples
- Element path:  
  `Patient/Demographics/Name/First`

- Attribute path:  
  `Patient/Demographics/Name/@type`

### Receiver vs Sender access
- Receiver value:  
  `Patient/ID`
- Sender value:  
  `'Sender Name' Patient/ID`  
  `'Sender ID' Patient/ID`

---

## JSON Paths

The Version 4 and Version 5 workflow engines use the same JSON field path syntax shown below.

### Syntax

Use property names separated by `/`, without a leading slash. For an array, put a **1-based** index after its property name. Write a JSON property name as it appears in the message, such as `type`.

Given this sample:

```json
{"patient":{"name":[{"given":"Ada"},{"given":"Mira"}],"type":"sample"}}
```

| Workflow field path | Value |
| --- | --- |
| `patient/name[1]/given` | `Ada` |
| `patient/name[2]/given` | `Mira` |
| `patient/type` | `sample` |

Use the **workflow field path** for saved bindings in both versions, including when authoring workflows via MCP in Version 5. A JSON Pointer such as `/patient/name/0/given` identifies a location in JSON using a different, zero-based notation. Save the slash-separated workflow field path shown in the first column.

### Receiver vs Sender access
- Receiver value:  
  `Patient/ID`
- Sender value:  
  `'Sender Name' Patient/ID`  
  `'Sender ID' Patient/ID`

---

## FHIR Paths

A FHIR message uses the syntax of JSON paths, in JSON and in XML. Words in brackets can also choose an item by what it is, and a record of a bundle starts with its kind.

### Examples
- `Patient/name/family`  
  The family name of the patient in a bundle

- `Patient/identifier[MR]/value`  
  The medical record number, wherever it stands in the list

- `Observation[8867-4]/valueQuantity/value`  
  The value of the result with the LOINC code 8867-4

See [FHIR fields and codes](fhir/fields-and-codes.md) for all of the syntax.

---

## CSV Paths

### Syntax
- Use **column ordinals (0-based)** in brackets
- Row selection is **not supported**
- If the column order isn’t obvious, instructions must list the presumed column order

### Examples
- Valid:  
  `[5]`
- Invalid:  
  `[Name]`

### Receiver vs Sender access
- Receiver value:  
  `[2]`
- Sender value:  
  `'Sender Name' [1]`  
  `'Sender ID' [1]`

---

## SQL Paths (Query Results)

### Syntax
For query results, paths behave like CSV, but:
- Use **column positions (1-based)** in brackets
- Multiple rows / multiple result sets are **not supported**
  - If needed, the instructions should explicitly say the action must be coded.

### Examples
- Valid:  
  `[5]`
- Invalid:  
  `[Name]`

### Receiver vs Sender access
- Receiver value:  
  `[2]`
- Sender value:  
  `'Sender Name' [1]`  
  `'Sender ID' [1]`

---

## Practical Patterns You’ll Use Often

### Pattern A — Receiver → Variable → Message
1) Set variable from receiver path  
   `Set ${PatientID} from PID-3.1`
2) Insert `${PatientID}` into the current activity’s message via mapping transformer

### Pattern B — DB Sender result → TCP Sender message
1) DB sender returns columns (SQL paths like `[1]`, `[2]`, …)  
2) TCP sender transformer references DB sender explicitly:  
   `Map the value from 'DB Insert Patient Encounter' [1] to replace PID-3.1`

---

