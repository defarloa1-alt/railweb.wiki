Architecture Handoff (artifact:architecture-brief)

Quality scenarios

QS1 (Traceability): Given N segments, when report runs, then ≥95% have valid source_id+timestamp (Analysis).

QS2 (Provenance): For each artifact build, all front-matter fields present (Inspection).

QS3 (Resilience): On transient 5xx/timeout, executor retries at 0.5s, 1.0s, 2.0s then fails with typed error (Test).

Interface constraints

Env: OPENAI_MODEL (default gpt-4o), OPENAI_API_KEY, ELEVENLABS_API_KEY.

JSON contract for LLM output: { script: string, show_notes: string[] }.

Compliance constraints

CI must fail if handoff schema or checklist not updated.

No automatic PRs/uploads; human approval required.

Candidate components & satisfies mapping

component,description,satisfies
mirror.api,FastAPI server for validation/ingest/generate_index,req:rail/railweb/mirror-api;req:rail/railweb/handoff-schema
executor.llm,Prompt execution with retries,nfr:rail/railweb/retry-backoff-schedule;req:rail/railweb/llm-model-env-config
validator.schema,JSON Schema validators,req:rail/railweb/handoff-schema;req:rail/railweb/golden-examples
extractor.json,Regex-based JSON extractor,req:rail/railweb/json-fragility-mitigation;req:rail/railweb/json-output-contract
provenance.tracer,Segment/source linker,nfr:rail/railweb/segment-traceability-95;req:rail/railweb/ingest-highlights-provenance
governance.ci,Workflow gates & badges,req:rail/railweb/ci-workflows;req:rail/railweb/ci-checklist