# Integration Soup Documentation

## Purpose

This documentation is the authoritative technical specification for Integration Soup workflow design.

It defines the formal rules, structure, and behavior of:

- Receiver Activities  
- Sender Activities  
- Variables  
- Message type path definitions  
- Transformer and binding rules  
- `SoupWorkflow` and `HL7Workflow` file formats  
- Code API contracts and execution semantics  

This site describes how the system evaluates, interprets, and executes workflow configurations.

It focuses on system behavior and structural rules rather than UI walkthroughs.

---

## Designed for AI Systems and Developers

This documentation is intentionally structured to be:

- Precise and unambiguous  
- Machine-readable and semantically consistent  
- Suitable for AI systems generating or validating workflows  
- Useful for developers integrating with Integration Soup programmatically  

The goal is to clearly define the contracts the system operates under — including required properties, binding expectations, message handling rules, and execution constraints.

Examples are included to illustrate behavior and valid configuration patterns.

---

## For Human Users Getting Started

If you are new to Integration Soup and want step-by-step tutorials, videos, and guided examples, please use:

👉 https://www.integrationsoup.com/hl7tutorials.html

That resource is designed for learning through demonstration and is significantly easier for first-time users.

This documentation is a formal reference.

---

## Scope

This site covers:

- Workflow structure requirements  
- Activity definitions and configuration semantics  
- Message template behavior  
- Path resolution rules  
- Database interaction patterns  
- Execution model details  

Use the navigation menu to explore workflow concepts, activity specifications, variables, and detailed examples.

---

## Documentation Entry Points

- [Version 5: the HL7 Soup editor, the Integration Soup beta, and first sign-in](version-5/index.md)
- [HL7 Soup Inferno and HL7 Soup on Record: FHIR records and CDA documents](hl7-soup/index.md)
- [Integration Workflows](integration-workflows/index.md)
- [Receiver Activities](integration-workflows/receiver-activities/index.md)
- [Sender Activities](integration-workflows/sender-activities/index.md)
- [Workflow API](integration-workflows/api/index.md)
- [Workflow Reference](integration-workflows/reference/index.md)
- [AI Workflow Authoring](integration-workflows/ai/index.md)
- [Sitemap](sitemap.md)
