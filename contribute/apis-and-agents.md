# Web APIs and MCP-compatible agent access

MaterialsAtlas entry point: [Open Resources](https://materialsatlas.org/research/open-resources).

OpenMatAI supports machine-readable access so developers and controlled AI agents can discover and use materials resources without a custom integration for every project.

## Web API records

Describe the base URL, API version, authentication, rate limits, resource and task endpoints, input/output schemas, units, errors, provenance fields, and examples. State whether an endpoint reads metadata, performs computation, writes data, or invokes an external service.

## MCP-compatible records

Describe the server, exposed resources and tools, protocol version, transport, authorization, capability discovery, human-approval behavior, and audit trail. Every tool needs a precise description, input/output schema, side-effect declaration, scientific limitations, and risk tier.

## Safety requirements

- Use scoped credentials and least privilege.
- Separate metadata retrieval from computation and data modification.
- Require human approval for consequential actions.
- Isolate untrusted code, model files, and agent-invoked computation.
- Preserve resource version, input, output, and provenance.
- Never expose secrets, private data, unrestricted file-system access, or arbitrary shell execution.

An MCP tool call does not establish that a scientific result is valid.
