# GenAI-Driven Occupational Safety Analysis

A web-based research prototype integrating Generative AI (GenAI), Knowledge Graphs (KGs), Retrieval-Augmented Generation (RAG), and Model-Driven Engineering (MDE) for occupational safety analysis. The frontend and backend are embedded in a single importable Node-RED flow.

## Features

- Multimodal knowledge extraction from text, images and preprocessed BIM/IFC or IoT data.
- KG construction with source references and parameterized Neo4j import statements.
- Jurisdiction-aware regulatory retrieval using lexical relevance ranking.
- Multi-role process extraction with PlantUML and JSON outputs.
- Candidate Cypher and process safety rule generation.
- Human-in-the-loop approval and deterministic process verification.
- Browser-based visualization and export of engineering artefacts.

## Architecture

```mermaid
flowchart TD
    A[Embedded HTML GUI / REST API] --> B[Input normalization and regulatory retrieval]
    B --> C[OpenAI: KG extraction]
    C --> D[OpenAI: Process extraction]
    D --> E[OpenAI: Safety rule generation]
    E --> F[Draft case in Node-RED context]
    F --> G[Expert review and approval]
    G --> H[Deterministic process verification]
    H --> I[Findings and Neo4j / PlantUML export]
```

The three GenAI stages use the OpenAI Chat Completions API with JSON responses. Images are supplied to the knowledge and process extraction stages. The API key remains on the backend.

## Requirements

- Node.js and npm compatible with your Node-RED version.
- Node-RED (`npm install -g node-red`).
- OpenAI API key with API billing and access to a compatible multimodal model.
- Modern web browser.

No additional Node-RED packages or separate web server are required. Neo4j and PlantUML tools are optional for external processing of exported artefacts.

## Installation

Clone or download this repository. In Windows Command Prompt (CMD):

```cmd
npm install -g node-red
set "OPENAI_API_KEY=YOUR_API_KEY"
set "OPENAI_MODEL=gpt-4o-mini"
node-red
```

On Linux/macOS:

```bash
export OPENAI_API_KEY="YOUR_API_KEY"
export OPENAI_MODEL="gpt-4o-mini"
node-red
```

1. Open the Node-RED editor at http://localhost:1880.
2. Select **Menu → Import → select a file** and import `occupational_safety_unified.json`.
3. Remove or disable older versions of the safety flow to avoid duplicate HTTP endpoints.
4. Click **Deploy**.
5. Open the workbench at http://localhost:1880/safety.

Never commit API keys to Git. Revoke and replace any exposed key. Start Node-RED from the same terminal in which the environment variables were configured.

## Usage

1. Load a safe or unsafe maintenance example, or supply your own workplace description, images and structured data.
2. Specify the jurisdiction and applicable regulatory passages or internal safety requirements.
3. Run GenAI analysis and inspect the extracted KG, process model, retrieved passages and candidate rules.
4. Review the artefacts with a qualified safety expert. Submit feedback through a new analysis if corrections are required.
5. Enter the reviewer name, confirm approval and execute verification.
6. Inspect findings and export the relevant artefacts.

## REST API

Base URL: `http://localhost:1880`

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/safety` | Embedded HTML workbench |
| POST | `/safety/analyze` | Retrieve regulatory passages and generate KG, process and candidate rules |
| POST | `/safety/verify` | Verify an explicitly approved draft and export graph artefacts |

### Analysis request

Save the following as `safety_example.json`:

```json
{
  "jurisdiction": "DE",
  "sources": [
    {
      "id": "S1",
      "text": "A technician maintains pump P01 without isolation. A worker resumes operation without inspection."
    }
  ],
  "regulations": [
    {
      "id": "R1",
      "jurisdiction": "DE",
      "text": "Illustrative internal rules: Equipment isolation must precede maintenance. Supervisor inspection must follow maintenance."
    }
  ]
}
```

Optional source fields include `data` (structured JSON) and `image_url` (image URL or supported data URL). Optional top-level `feedback` supplies expert comments for a new analysis. The example requirements are illustrative, not verified German legal provisions.

Windows CMD:

```cmd
curl -X POST http://localhost:1880/safety/analyze ^
  -H "Content-Type: application/json" ^
  -d "@safety_example.json" -o safety_results.json
```

The response contains `case_id`, `status`, `sources`, `retrieved`, `kg`, `process`, `rules` and other case context. The initial status is `pending_expert_review`.

### Verification request

After reviewing the draft, replace `YOUR_CASE_ID` with the returned identifier:

```cmd
curl -X POST http://localhost:1880/safety/verify ^
  -H "Content-Type: application/json" ^
  -d "{\"case_id\":\"YOUR_CASE_ID\",\"approved\":true,\"reviewer\":\"Safety expert\"}"
```

The response includes `process_results`, `neo4j_import`, `graph_rules`, `plantuml` and `limitations`. Candidate graph rules are not executed automatically.

## Verification rules

| Type | Meaning |
| --- | --- |
| `before` | Activity must precede the reference activity |
| `after` | Activity must follow the reference activity on terminating paths |
| `after-true` | Activity required following a true decision branch |
| `after-false` | Activity required following a false decision branch |
| `role` | Activity must have the specified responsible role |

Rules refer to process activity IDs and retrieved regulatory chunk IDs. Findings can include violations, unverified sources, unreachable or non-applicable constraints, and no finite-path violation found. Absence of detected violations is not proof of compliance.

## Regulatory retrieval

| Parameter | Value |
| --- | --- |
| Chunk size | 600 characters |
| Overlap | 200 characters |
| Maximum retrieved chunks | 12 |
| Ranking | Lexical term overlap |
| Jurisdiction | Exact match for tagged regulations; untagged passages are also eligible |

Regulations are supplied by the user; the prototype does not automatically retrieve or authenticate current legislation from external sources.

## Repository contents

| File | Description |
| --- | --- |
| `occupational_safety_unified.json` | Complete single-tab Node-RED flow, including embedded HTML/CSS/JavaScript GUI |
| `README.md` | Installation, usage and API documentation |
| `safety_example.json` | Optional standalone example request for API testing |

## Screenshots

<!-- Add actual screenshots after deployment, for example:
![Node-RED workflow](docs/images/node-red-flow.png)
![Occupational safety workbench](docs/images/safety-workbench.png)
-->

## Limitations and security

- This is a research demonstrator, not a certified safety or regulatory compliance system.
- Raw PDF, DOCX and IFC files require preprocessing; BIM/IFC data is accepted in structured form.
- Retrieval is lexical rather than embedding-based; PlantUML and JSON are generated jointly rather than through deterministic M2M transformation.
- Neo4j import statements use generic `SafetyEntity` nodes and `SAFETY_REL` relationships with type properties. Candidate Cypher queries require expert review and alignment with this schema before external execution.
- Process checks do not establish correctness for infinite loops or concurrent execution. Generated models and rules may be incomplete or incorrect.
- Draft cases are stored in Node-RED flow context; persistence depends on runtime configuration.
- Keep the service local or configure authentication, authorization, HTTPS and request limits before exposing it externally. Reviewer names and approval flags alone do not authenticate experts.
- Input documents and images are transmitted to OpenAI. Do not submit confidential or personal workplace data without appropriate authorization.
- Live end-to-end execution has not been independently validated for this documentation.

## Research background

Based on the manuscript *Generative AI Workflow for Occupational Safety Analysis*, by Nenad Petrović, Dario Javor, Svetlana Raičević, Dragana Krstić and Suad Suljović.

The OpenAI-based prototype is distinct from the locally deployed Qwen-based experimental configuration described in the manuscript.

## License

No software license is specified here. The repository owner should select and add a license before public distribution.
