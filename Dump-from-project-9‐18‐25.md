# intake/assumptions.yaml
run_id: gpt-governance-20250918-pp01
project: gpt-governance
date: 2025-09-18
notes:
  - "Track governance checklist + CI tasks as intake items; implementation occurs outside intake/."
  - "No scope.yaml provided per instruction; this change introduces backlog/risks/milestones only."
id	title	details	component	owner	priority	status	target_date	labels
BL-001	Create GPT preview checklist	Add handoff/GPT-preview-checklist.md with the provided template text.	governance	RE	High	Todo	2025-09-19	checklist,docs
BL-002	Add PR template snippet	Ensure .github/pull_request_template.md includes GPT patch checklist section.	ci	RE	High	Todo	2025-09-19	pr-template,docs
BL-003	Enforce checklist in CI	Add .github/workflows/enforce-gpt-preview-checklist.yml to fail PRs when checklist not updated for GPT-related changes.	ci	RE	High	Todo	2025-09-19	workflow,quality-gate
BL-004	Optional: validate handoff schema	Add .github/workflows/validate-handoff.yml using ajv-cli and yq to validate handoff JSON/YAML.	ci	RE	Medium	Todo	2025-09-22	workflow,validation
BL-005	Add “Show CI policy” shortcut	Expose a shortcut/command to print CI policy snippet on demand.	ux	RE	Low	Todo	2025-09-23	shortcuts,docs

csv
Copy code
# intake/backlog.csv
id,title,details,component,owner,priority,status,target_date,labels
BL-001,Create GPT preview checklist,"Add handoff/GPT-preview-checklist.md with the provided template text.",governance,RE,High,Todo,2025-09-19,"checklist;docs"
BL-002,Add PR template snippet,"Ensure .github/pull_request_template.md includes GPT patch checklist section.",ci,RE,High,Todo,2025-09-19,"pr-template;docs"
BL-003,Enforce checklist in CI,"Add .github/workflows/enforce-gpt-preview-checklist.yml to fail PRs when checklist not updated for GPT-related changes.",ci,RE,High,Todo,2025-09-19,"workflow;quality-gate"
BL-004,Optional: validate handoff schema,"Add .github/workflows/validate-handoff.yml using ajv-cli and yq to validate handoff JSON/YAML.",ci,RE,Medium,Todo,2025-09-22,"workflow;validation"
BL-005,Add “Show CI policy” shortcut,"Expose a shortcut/command to print CI policy snippet on demand.",ux,RE,Low,Todo,2025-09-23,"shortcuts;docs"
csv
Copy code
# intake/risks.csv
risk_id,description,impact,likelihood,mitigation,owner,status,notes
R-001,"CI job blocks legitimate PRs (false positives).",Medium,Low,"Dry-run on sample PRs; allow override label.","RE",Open,"Document override procedure."
R-002,"Path/regex misses GPT-related files -> checklist not enforced.",High,Medium,"Broaden regex; add unit test PRs to validate.",RE,Open,"Review after first week."
R-003,"Contributor friction adopting new process.",Medium,Medium,"Update CONTRIBUTING.md; add examples.",RE,Open,"Include screenshots/gifs later."
csv
Copy code
# intake/milestones.csv
milestone_id,name,deliverables,target_date,owner,status,notes
M-01,Governance foundation,"BL-001; BL-002; BL-003",2025-09-19,RE,Planned,"Core checklist + CI gate in place."
M-02,Schema validation optional,"BL-004",2025-09-22,RE,Planned,"Enable if handoff schema exists."
M-03,Shortcut exposure,"BL-005",2025-09-23,RE,Planned,"Quality-of-life UX."
Run gpt-governance-20250918-pp01 from current intake.






Ask ChatGPT
