# PMX Agents

A multi-agent system for creating PMX (Partner Motion eXecution) project entries. A PSA (Partner Solutions Architect) interacts with an orchestrator that coordinates three specialist agents to produce structured, executive-ready project documentation for Microsoft partner engagements.

## Agents

### Orchestrator (`orchestrator-instructions.md`)
The central coordinator. Manages the end-to-end workflow: collects partner info, confirms partner type and project type with the PSA at each gate, and routes tasks to the three specialist agents in sequence. Enforces strict confirmation gates — nothing proceeds without PSA approval.

### Partner Lookup Agent (`partner-lookup-agent-instructions.md`)
A data lookup agent that searches the FY26 Americas Channel MPL spreadsheet for partner information. Returns structured JSON with the matched partner name, ID, business model, subsegment, and an inferred partner type (Distributor, SI, ISV, SSP, etc.). Supports partial name matching and handles not-found/reseller scenarios.

### PMX Guidelines Agent (`pmx-guidelines-agent-instructions.md`)
The rules engine. Infers the project type (Pioneer Innovation, Build, or Modernize) from project context, selects eligible deliverable types based on project type restrictions, maps context keywords to deliverables, and assigns RFY (Reach/Frequency/Yield) codes for Distributor partners. Enforces a max of 5 deliverables per project.

### PMX Output Generator (`pmx-output-generator-instructions.md`)
The formatting agent. Takes all confirmed decisions and produces the final output: a project title (`FY26 – <Partner> <Description>`), a concise project objective, and three summary tables (Partner Information, Project Summary, Deliverables). Handles reseller attribution logic in titles and adds RFY columns for Distributor partners.

## Workflow

1. **Partner Lookup** — Find and validate partner in the MPL
2. **Confirm Partner Type** — PSA confirms or overrides the inferred type
3. **Collect Project Context** — PSA provides transcript, email, or summary
4. **Infer & Confirm Project Type** — Guidelines agent infers; PSA confirms
5. **Generate Deliverables** — Guidelines agent selects deliverables and types
6. **Generate Final Output** — Output generator formats everything
7. **Present to PSA** — Final review
