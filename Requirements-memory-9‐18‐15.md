run:
  run_id: run-2025-09-18-railweb-r01
  date: 2025-09-18
  domain: rail/railweb
  agent: requirements-gpt
  status: draft

intake_schema:
  name: Railweb v1
  required_files:
    - intake/assumptions.yaml
    - intake/scope.yml
    - intake/milestones.csv
    - intake/risks.csv
    - intake/success_criteria.yaml
  optional_files:
    - intake/backlog.csv
  gaps:
    backlog_csv_present: unknown  # optional; must be flagged if missing
  provenance_front_matter:
    fields: [uid, source, source_commit, run_id, date_synced]
  id_prefixes:
    requirements: "req:rail/railweb/"
    nonfunctional: "nfr:rail/railweb/"
    milestones: "ms:rail/railweb/"
  safety_policy:
    hardware_requirements_require_safety_ack: true

artifacts:
  - path: handoff/requirements-to-planner-architect.md
    type: handoff/human-readable
  - path: handoff/requirements-to-planner-architect.yaml
    type: handoff/machine-readable
  - path: handoff/requirements-to-planner-architect.json
    type: handoff/machine-readable
  - path: handoff/requirements-to-planner-architect.schema.json
    type: schema/json
  - path: examples/requirements-to-planner-architect.example.json
    type: example/json
  - path: examples/requirements-to-planner-architect.example.yaml
    type: example/yaml
  - path: out_audio.metadata.json
    type: metadata/json
  - path: debug_ui/provenance_viewer.html
    type: ui/html
  - path: mirror/
    type: service/fastapi
    endpoints: ["/validate_handoff", "/ingest_handoff", "/generate_index"]

governance:
  ci:
    - name: enforce-gpt-preview-checklist.yml
      rule: "PR fails if GPT files change and handoff/GPT-preview-checklist.md not updated"
    - name: validate-handoff.yml
      rule: "Validate YAML/JSON handoff files against schema"
  docs:
    - handoff/GPT-preview-checklist.md
    - .github/pull_request_template.md
  badges:
    - workflow: enforce-gpt-preview-checklist.yml
    - workflow: validate-handoff.yml
  policy:
    reviewers: "MyGPTs = human-facing reviewers"
    automation_surface: "Assistants API mirror = canonical"

llm_pipeline_impacts:
  constraints:
    - OPENAI_MODEL env var (default: gpt-4o)
    - JSON output contract: {script, show_notes}
  nfr_retries:
    attempts: 3
    schedule_seconds: [0.5, 1.0, 2.0]
  risks:
    - id: R13
      title: Accidental publish
      mitigation: "CI checklist + protected branches + dry-run gates"
    - id: R14
      title: API key exposure
      mitigation: "Secrets scanning + CI checks + mirror API isolation"
    - id: R15
      title: LLM JSON fragility
      mitigation: "Regex extraction + schema validation + unit tests"

nfrs:
  - id: nfr:rail/railweb/segment-traceability-95
    measure: "segments_with_valid_source / total_segments"
    target: ">= 0.95"
    verification: Analysis
    time_bound: "per run"
  - id: nfr:rail/railweb/provenance-completeness-100
    measure: "provenance_fields_present / required_fields"
    target: "== 1.0"
    verification: Inspection
    time_bound: "per artifact build"

milestones:
  - id: ms:rail/railweb/demo-dry-run
    when: "before first PR merge affecting production"
    entry_criteria: ["DRY_RUN=1", "no external API calls", "handoff validated"]
  - id: ms:rail/railweb/gated-real-run
    when: "post-approval"
    entry_criteria: ["DRY_RUN=0", "checklist green", "secrets validated"]

assumptions:
  - Codebase in Python with FastAPI for mirror/.
  - No hardware scope in Railweb v1; safety_ack not applicable.
  - Readwise-like audio highlights available as inputs.
  - Git-based repo with CI on pull requests.

contacts:
  product_owner: "Tony DeFarlo"
  planner_gpt: "Project Planner"
  architect_gpt: "Architect"


package rail::railweb::requirements {

  requirement def railweb_req {
    id: String;
    title: String;
    type: String;            // Stakeholder | System | Derived | Nonfunctional | Constraint | Governance
    text: String;
    rationale: String;
    verification: String;    // Test | Analysis | Demonstration | Inspection
    acceptance_criteria: String;
    source: String;
  }

  // Intake & Provenance
  requirement req:rail/railweb/intake-required-files : railweb_req {
    id = "req:rail/railweb/intake-required-files";
    title = "Validate Intake Schema and flag optional backlog";
    type = "System";
    text = "The system SHALL validate presence of intake/assumptions.yaml, intake/scope.yml, intake/milestones.csv, intake/risks.csv, intake/success_criteria.yaml and SHALL flag intake/backlog.csv as an optional gap if missing.";
    rationale = "Complete inputs ensure reproducible runs and provenance.";
    verification = "Test";
    acceptance_criteria = "Running validator on a repo missing only backlog.csv returns PASS with a single GAP note; missing any required file returns FAIL with list of missing files.";
    source = "Handoff Summary §1";
  }

  requirement req:rail/railweb/provenance-front-matter : railweb_req {
    id = "req:rail/railweb/provenance-front-matter";
    title = "Provenance front-matter fields on generated artifacts";
    type = "System";
    text = "All generated artifacts SHALL include front-matter fields {uid, source, source_commit, run_id, date_synced}.";
    rationale = "Traceability and auditability.";
    verification = "Inspection";
    acceptance_criteria = "Rendered MD/YAML/JSON files contain all five fields with non-null values.";
    source = "Handoff Summary §1";
  }

  requirement req:rail/railweb/id-prefixes-enforced : railweb_req {
    id = "req:rail/railweb/id-prefixes-enforced";
    title = "Enforce ID prefixes";
    type = "Constraint";
    text = "Identifiers SHALL use prefixes: req:rail/railweb/… for requirements, nfr:rail/railweb/… for nonfunctionals, ms:rail/railweb/… for milestones.";
    rationale = "Consistent cross-tool references.";
    verification = "Analysis";
    acceptance_criteria = "Schema check rejects any ID not matching ^(req|nfr|ms):rail/railweb/.+";
    source = "Handoff Summary §1";
  }

  // Metadata JSON (Audio)
  requirement req:rail/railweb/audio-metadata-schema : railweb_req {
    id = "req:rail/railweb/audio-metadata-schema";
    title = "Audio metadata JSON fields";
    type = "System";
    text = "File out_audio.metadata.json SHALL include fields {run_id, generated_at, llm.model, tts_provider, audio_generated, audio_path, highlights_provenance}.";
    rationale = "Downstream analytics and audits.";
    verification = "Inspection";
    acceptance_criteria = "JSON Schema validation passes with all fields present and correctly typed.";
    source = "Handoff Summary §2";
  }

  requirement req:rail/railweb/ingest-highlights-provenance : railweb_req {
    id = "req:rail/railweb/ingest-highlights-provenance";
    title = "Ingest highlights with provenance";
    type = "Derived";
    text = "The system SHALL ingest audio/text highlights and attach per-segment provenance to each.";
    rationale = "Supports traceability KPI.";
    verification = "Test";
    acceptance_criteria = "≥95% of segments contain a valid source reference and timestamp.";
    source = "Handoff Summary §2";
  }

  requirement req:rail/railweb/dry-run-gating : railweb_req {
    id = "req:rail/railweb/dry-run-gating";
    title = "Dry-run gating";
    type = "System";
    text = "When DRY_RUN=1 the system SHALL skip external API calls and produce artifacts marked as dry-run.";
    rationale = "Safe previews and CI.";
    verification = "Demonstration";
    acceptance_criteria = "Setting DRY_RUN=1 yields zero external requests (captured by network mock) and artifacts labeled 'dry-run'.";
    source = "Handoff Summary §2";
  }

  requirement req:rail/railweb/audio-synthesis-disabled-default : railweb_req {
    id = "req:rail/railweb/audio-synthesis-disabled-default";
    title = "Audio synthesis disabled by default";
    type = "System";
    text = "Audio synthesis SHALL be disabled by default unless explicitly enabled.";
    rationale = "Cost control and safety.";
    verification = "Test";
    acceptance_criteria = "Fresh install produces no audio files unless config.enable_audio=true.";
    source = "Handoff Summary §2";
  }

  requirement req:rail/railweb/no-auto-uploads-prs : railweb_req {
    id = "req:rail/railweb/no-auto-uploads-prs";
    title = "No automatic uploads/PRs";
    type = "Governance";
    text = "The system SHALL NOT perform automatic uploads or open PRs; all publishing actions require human approval.";
    rationale = "Prevents accidental publish (R13).";
    verification = "Analysis";
    acceptance_criteria = "Static scan finds no code paths that push to remote without explicit flag and checklist pass.";
    source = "Handoff Summary §2";
  }

  // LLM Prompt Impacts
  requirement req:rail/railweb/llm-model-env-config : railweb_req {
    id = "req:rail/railweb/llm-model-env-config";
    title = "OPENAI_MODEL environment configuration";
    type = "Constraint";
    text = "The system SHALL read OPENAI_MODEL from environment with default value 'gpt-4o'.";
    rationale = "Configurable model selection.";
    verification = "Test";
    acceptance_criteria = "Unset env -> gpt-4o; set env -> chosen model reflected in out_audio.metadata.json.llm.model.";
    source = "Handoff Summary §3";
  }

  requirement nfr:rail/railweb/retry-backoff-schedule : railweb_req {
    id = "nfr:rail/railweb/retry-backoff-schedule";
    title = "Retry/backoff policy";
    type = "Nonfunctional(Reliability)";
    text = "Transient LLM/API calls SHALL use 3 retries with exponential backoff delays [0.5s, 1.0s, 2.0s].";
    rationale = "Improve resilience while bounding latency.";
    verification = "Test";
    acceptance_criteria = "Fault-injection test shows three attempts with specified delays before fail.";
    source = "Handoff Summary §3";
  }

  requirement req:rail/railweb/json-output-contract : railweb_req {
    id = "req:rail/railweb/json-output-contract";
    title = "LLM JSON output contract";
    type = "Constraint";
    text = "LLM output SHALL conform to JSON contract containing keys {script, show_notes}.";
    rationale = "Interoperability with downstream tools.";
    verification = "Test";
    acceptance_criteria = "Schema validation passes and consumers parse successfully across 10 sample prompts.";
    source = "Handoff Summary §3";
  }

  requirement req:rail/railweb/json-fragility-mitigation : railweb_req {
    id = "req:rail/railweb/json-fragility-mitigation";
    title = "Mitigate LLM JSON fragility";
    type = "Derived";
    text = "Implement regex-based JSON extraction and unit tests before schema validation to handle spurious text.";
    rationale = "Reduce parse failures (R15).";
    verification = "Test";
    acceptance_criteria = "Given 20 malformed samples, extractor yields valid JSON ≥95% and passes schema validation.";
    source = "Handoff Summary §3";
  }

  // Machine-readable handoff
  requirement req:rail/railweb/machine-readable-handoff-files : railweb_req {
    id = "req:rail/railweb/machine-readable-handoff-files";
    title = "Produce handoff bundle";
    type = "System";
    text = "Create handoff files: .md (human), .yaml, and .json (machine).";
    rationale = "Dual consumption by GPTs and CI.";
    verification = "Inspection";
    acceptance_criteria = "All three files generated per run and committed to handoff/.";
    source = "Handoff Summary §4";
  }

  requirement req:rail/railweb/handoff-schema : railweb_req {
    id = "req:rail/railweb/handoff-schema";
    title = "JSON Schema for handoff";
    type = "System";
    text = "Provide handoff/requirements-to-planner-architect.schema.json covering fields {id, title, summary, scope, constraints, artifacts, requirements, acceptance_criteria, provenance, contacts, notes}.";
    rationale = "Validation and CI gate.";
    verification = "Inspection";
    acceptance_criteria = "validate-handoff.yml passes for .json and .yaml files.";
    source = "Handoff Summary §4";
  }

  requirement req:rail/railweb/golden-examples : railweb_req {
    id = "req:rail/railweb/golden-examples";
    title = "Golden example handoffs";
    type = "System";
    text = "Publish .example.json and .example.yaml that conform to the schema.";
    rationale = "Developer guidance and tests.";
    verification = "Test";
    acceptance_criteria = "CI test loads examples and validates schema with 0 errors.";
    source = "Handoff Summary §4";
  }

  // Backlog & Risks
  requirement req:rail/railweb/backlog-expanded : railweb_req {
    id = "req:rail/railweb/backlog-expanded";
    title = "Expanded backlog fields";
    type = "System";
    text = "Update backlog.csv to include estimate_sp and normalized owner values.";
    rationale = "Planner-ready scope.";
    verification = "Inspection";
    acceptance_criteria = "CSV contains estimate_sp column and owner values in canonical list.";
    source = "Handoff Summary §5";
  }

  requirement req:rail/railweb/risks-updated-r13-r15 : railweb_req {
    id = "req:rail/railweb/risks-updated-r13-r15";
    title = "Add risks R13–R15";
    type = "System";
    text = "Append risks: R13 Accidental publish, R14 API key exposure, R15 LLM JSON fragility.";
    rationale = "Governance completeness.";
    verification = "Inspection";
    acceptance_criteria = "risks.csv contains three new rows with mitigation fields populated.";
    source = "Handoff Summary §5";
  }

  // CI & Governance
  requirement req:rail/railweb/ci-checklist : railweb_req {
    id = "req:rail/railweb/ci-checklist";
    title = "Preview checklist maintained";
    type = "Governance";
    text = "handoff/GPT-preview-checklist.md SHALL be updated with every patch affecting GPT files.";
    rationale = "Process discipline.";
    verification = "Inspection";
    acceptance_criteria = "PRs touching GPT assets that lack checklist diff are rejected by CI.";
    source = "Handoff Summary §6";
  }

  requirement req:rail/railweb/pr-template-enforces-checklist : railweb_req {
    id = "req:rail/railweb/pr-template-enforces-checklist";
    title = "PR template enforcement";
    type = "Governance";
    text = ".github/pull_request_template.md SHALL require checklist confirmation.";
    rationale = "Human acknowledgment.";
    verification = "Inspection";
    acceptance_criteria = "Template includes required checklist section.";
    source = "Handoff Summary §6";
  }

  requirement req:rail/railweb/ci-workflows : railweb_req {
    id = "req:rail/railweb/ci-workflows";
    title = "CI workflows for enforcement and validation";
    type = "System";
    text = "Provide enforce-gpt-preview-checklist.yml and validate-handoff.yml; expose badges in README.";
    rationale = "Automated governance.";
    verification = "Demonstration";
    acceptance_criteria = "Both workflows run on PRs and badges display current status.";
    source = "Handoff Summary §6";
  }

  requirement req:rail/railweb/mirror-api : railweb_req {
    id = "req:rail/railweb/mirror-api";
    title = "Mirror API endpoints";
    type = "System";
    text = "Provide FastAPI server with endpoints /validate_handoff, /ingest_handoff, /generate_index.";
    rationale = "Canonical automation surface.";
    verification = "Test";
    acceptance_criteria = "All endpoints return 2xx with valid payloads; schema validation performed server-side.";
    source = "Handoff Summary §6";
  }

  requirement req:rail/railweb/policy-mygpts-reviewers : railweb_req {
    id = "req:rail/railweb/policy-mygpts-reviewers";
    title = "Policy separation: reviewers vs automation";
    type = "Governance";
    text = "MyGPTs function as human-facing reviewers; Assistants API mirror is the canonical automation surface.";
    rationale = "Clear responsibility boundaries.";
    verification = "Analysis";
    acceptance_criteria = "Docs reflect policy; CI/mirror flows align.";
    source = "Handoff Summary §6";
  }

  // Shortcuts & Collaboration
  requirement req:rail/railweb/shortcuts-commands : railweb_req {
    id = "req:rail/railweb/shortcuts-commands";
    title = "Operator shortcuts";
    type = "System";
    text = "Provide shortcuts: 'New run', 'Display requirements', 'Export table', 'Show backlog', 'Export backlog', 'Show diagram', 'Planner handoff', 'Architect handoff', 'Show CI policy'.";
    rationale = "Speed common ops.";
    verification = "Demonstration";
    acceptance_criteria = "Each shortcut produces the expected artifact or view in a local session.";
    source = "Handoff Summary §7";
  }

  requirement req:rail/railweb/collab-planner : railweb_req {
    id = "req:rail/railweb/collab-planner";
    title = "Planner collaboration hooks";
    type = "Stakeholder";
    text = "Planner SHALL reflect optional backlog presence, triage R13–R15, manage priorities/estimates, and schedule demo dry-run then gated real-run.";
    rationale = "Planning integration.";
    verification = "Inspection";
    acceptance_criteria = "Planner backlog and milestones include hooks and risk triage outcomes.";
    source = "Handoff Summary §8";
  }

  requirement req:rail/railweb/collab-architect : railweb_req {
    id = "req:rail/railweb/collab-architect";
    title = "Architect collaboration hooks";
    type = "Stakeholder";
    text = "Architect SHALL define API interface contracts (OPENAI_MODEL, OPENAI_API_KEY, ELEVENLABS_API_KEY), enforce JSON schema, document retry/backoff, expand metadata schema for segment arrays, and align architecture brief with constraints and NFRs.";
    rationale = "Architecture readiness.";
    verification = "Inspection";
    acceptance_criteria = "Architecture brief includes contracts, quality scenarios, and component mapping to requirements.";
    source = "Handoff Summary §8";
  }

  // Nonfunctionals from §2
  requirement nfr:rail/railweb/segment-traceability-95 : railweb_req {
    id = "nfr:rail/railweb/segment-traceability-95";
    title = "Segment→source traceability ≥95%";
    type = "Nonfunctional(Compliance)";
    text = "At least 95% of segments SHALL have source linkage (doc+timestamp).";
    rationale = "Auditability.";
    verification = "Analysis";
    acceptance_criteria = "Traceability report shows rate ≥0.95 each run.";
    source = "Handoff Summary §2";
  }

  requirement nfr:rail/railweb/provenance-completeness-100 : railweb_req {
    id = "nfr:rail/railweb/provenance-completeness-100";
    title = "Provenance completeness 100%";
    type = "Nonfunctional(Compliance)";
    text = "All generated artifacts SHALL include complete provenance fields.";
    rationale = "Full accountability.";
    verification = "Inspection";
    acceptance_criteria = "0 missing fields across all artifacts per run.";
    source = "Handoff Summary §2";
  }
}

flowchart LR
  subgraph Intake
    A[req:…/intake-required-files]
    B[req:…/provenance-front-matter]
    C[req:…/id-prefixes-enforced]
  end
  subgraph Audio
    D[req:…/audio-metadata-schema]
    E[req:…/ingest-highlights-provenance]
    F[req:…/dry-run-gating]
    G[req:…/audio-synthesis-disabled-default]
  end
  subgraph LLM & Contracts
    H[req:…/llm-model-env-config]
    I[nfr:…/retry-backoff-schedule]
    J[req:…/json-output-contract]
    K[req:…/json-fragility-mitigation]
  end
  subgraph Handoff
    L[req:…/machine-readable-handoff-files]
    M[req:…/handoff-schema]
    N[req:…/golden-examples]
  end
  subgraph Governance & CI
    O[req:…/backlog-expanded]
    P[req:…/risks-updated-r13-r15]
    Q[req:…/ci-checklist]
    R[req:…/pr-template-enforces-checklist]
    S[req:…/ci-workflows]
    T[req:…/mirror-api]
    U[req:…/policy-mygpts-reviewers]
  end
  subgraph Stakeholders
    V[req:…/collab-planner]
    W[req:…/collab-architect]
  end
  X[nfr:…/segment-traceability-95]
  Y[nfr:…/provenance-completeness-100]

  E --> X
  A --> Y
  B --> Y
  C -. constrains .-> M
  J -. constrains .-> M
  K --> J
  L --> M
  N --> M
  F -->|supports| ms[ms:…/demo-dry-run]
  Q --> S
  R --> S
  O --> V
  P --> V


id,title,priority,effort_estimate_sp,dependencies,owner,acceptance_criteria
req:rail/railweb/handoff-schema,Handoff JSON Schema,P1,3,,requirements,"Schema validates fields; CI green"
req:rail/railweb/machine-readable-handoff-files,Produce handoff bundle,P1,2,req:rail/railweb/handoff-schema,requirements,"MD/YAML/JSON present each run"
req:rail/railweb/ingest-highlights-provenance,Ingest highlights provenance,P1,5,,architect,"≥95% segments linked"
req:rail/railweb/json-fragility-mitigation,Regex extraction + tests,P1,3,,architect,"≥95% malformed samples recovered"
req:rail/railweb/dry-run-gating,Dry-run gating,P1,2,,planner,"Zero external calls when DRY_RUN=1"
req:rail/railweb/ci-workflows,CI workflows and badges,P1,3,req:rail/railweb/handoff-schema,requirements,"Two workflows run on PR; badges visible"
req:rail/railweb/backlog-expanded,Expand backlog fields,P2,2,,planner,"estimate_sp + owner enum enforced"
req:rail/railweb/mirror-api,Mirror API endpoints,P2,5,req:rail/railweb/handoff-schema,architect,"3 endpoints return 2xx and validate payload"


