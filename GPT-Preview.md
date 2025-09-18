Welcome to the railweb wiki!
ere’s a simple Preview Checklist you can use every time before applying a patch. It helps you capture the important parts of the GPT’s behavior in case you need to roll back or compare.

✅ GPT Preview Checklist (before patching)
1. Context / Instructions

Copy the full context block (this is the GPT’s behavior brain).

Look for:

Operational mode (intake/runs folders, schema rules).

Handoff contracts (Planner / Architect).

Display/shortcut commands (Display requirements, Show diagram, etc.).

Any custom parsing rules or compliance checks.

2. UI Shortcuts

Check the list of shortcuts.

Copy them out so you know which commands are currently recognized.

Examples: New run, Display requirements, Show backlog, Planner handoff, etc.

3. Special Modes

Look for sections like Display requirements mode, Show diagram mode, etc.

Verify what columns are included in tables, and note if exports (CSV) are supported.

4. Operational Mode

Confirm intake pack file expectations (required vs optional).

Confirm run folder outputs (requirements.md, nodes.csv, etc.).

Check if latest/ symlink/pointer is described.

5. Contracts

Note the Planner handoff and Architect handoff rules.

Verify what gets exported (backlog CSV, risks, milestones, architecture brief).

6. Compliance & Validation

Note the ISO/IEC/IEEE 29148 validation rules.

Note safety/provenance enforcement (e.g., safety_ack, provenance front-matter).

7. New Additions

Highlight what’s being added in the patch (so you can compare after).

👉 Best practice: copy the context block into a scratch file each time you preview before patching. That way you always have a “last good config” you can roll back to.

Would you like me to create a template file (Markdown) for this checklist that you can keep in your repo, maybe under handoff/GPT-preview-checklist.md?

You said:
yes
ChatGPT said:

Here’s a ready-to-commit Markdown template for your repo. Save it as:

handoff/GPT-preview-checklist.md

# GPT Preview Checklist

Use this checklist when hitting **Preview** in the GPT editor before applying a patch.  
Copy relevant sections into a scratch file to preserve the last session state.

---

## 1. Context / Instructions
- [ ] Copy the full **context block**.
- [ ] Note operational mode (intake/runs folders, schema rules).
- [ ] Note handoff contracts (Planner / Architect).
- [ ] Note custom parsing rules or compliance checks.

---

## 2. UI Shortcuts
- [ ] List all shortcuts currently recognized (e.g., `New run`, `Display requirements`, `Show backlog`, `Planner handoff`, `Architect handoff`, `Show diagram`).
- [ ] Note any export options (`Export table`, `Export backlog`).

---

## 3. Special Modes
- [ ] Record **Display requirements mode** columns.
- [ ] Record **Show backlog mode** columns.
- [ ] Note if CSV export is supported.

---

## 4. Operational Mode
- [ ] Confirm required intake files.
- [ ] Confirm optional intake files.
- [ ] Confirm run folder outputs (`requirements.md`, `nodes.csv`, `edges.csv`, etc.).
- [ ] Check if `latest/` pointer is supported.

---

## 5. Contracts
- [ ] Planner handoff rules (backlog CSV, risks, milestones).
- [ ] Architect handoff rules (architecture brief, NFRs, constraints).

---

## 6. Compliance & Validation
- [ ] ISO/IEC/IEEE 29148 validation rules (clarity, traceability, feasibility).
- [ ] Safety/provenance enforcement (`safety_ack`, provenance front-matter).

---

## 7. New Additions (Patch Delta)
- [ ] Highlight what the new patch will add/change.
- [ ] Compare to previous context after patch is applied.

---

### Notes
Keep a scratch file of each context block before patching. This ensures you always have a rollback point if a patch introduces errors.


Would you like me to also create a CI reminder snippet (for your repo’s PR template) that says “Attach GPT-preview-checklist.md before merging any GPT patch”?

You said:
yes
ChatGPT said:

Perfect. Here’s a PR template snippet you can add to your repo so every GPT patch review includes the checklist. Save it as .github/pull_request_template.md or append it to your existing PR template.

# Pull Request: GPT Behavior Patch

## Summary
- Describe the purpose of this GPT patch (what’s being added/changed).

## Checklist

### 📋 GPT Preview
- [ ] Ran **Preview** before applying patch.
- [ ] Captured last session context and saved notes in `handoff/GPT-preview-checklist.md`.

### ⚙️ Patch Delta
- [ ] Documented **new shortcuts / modes** added.
- [ ] Documented **changes to intake/operational mode**.
- [ ] Documented **changes to Planner/Architect handoff contracts**.

### ✅ Validation
- [ ] Verified ISO/IEC/IEEE 29148 rules still enforced.
- [ ] Verified provenance (`run_id`, `date_synced`, `source_commit`) handled correctly.
- [ ] Verified safety_ack logic (if hardware control requirements present).
- [ ] Validated schema updates for `handoff/*.yaml|json` (if touched).

---

## Reviewer Notes
- Please review context changes carefully against the last session notes.
- Ensure no required intake files or outputs were removed without replacement.
- Confirm Planner/Architect handoff alignment.


👉 This way, every GPT-related PR in your repo will remind contributors to:

Run Preview before patching.

Save last session notes.

Validate context changes and handoff contracts.

Would you like me to also generate a CI job (GitHub Actions) that fails the PR if handoff/GPT-preview-checklist.md wasn’t updated?

You said:
y
ChatGPT said:
Thought for 57s

Awesome — here’s a GitHub Actions CI job that fails PRs if handoff/GPT-preview-checklist.md wasn’t updated when GPT-related files changed. I also added a tiny “Show CI policy” shortcut to the GPT so you can print this snippet on demand.

.github/workflows/enforce-gpt-preview-checklist.yml
name: Enforce GPT Preview Checklist

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    paths:
      - "handoff/**"
      - "intake/**"
      - "runs/**"
      - "openapi/**"
      - "mirror/**"
      - ".github/**"
      - "**/Requirements Engineer (SysML v2)**"
      - "**/*.gpt.md"

jobs:
  enforce-checklist:
    name: Ensure GPT preview checklist updated
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Detect changed files
        id: diff
        run: |
          base="${{ github.event.pull_request.base.sha }}"
          head="${{ github.event.pull_request.head.sha }}"
          git diff --name-only "$base" "$head" > changed.txt
          echo "Changed files:"
          cat changed.txt

      - name: Determine if GPT-related files changed
        id: gpt_changed
        run: |
          if grep -Eq '^(handoff/|intake/|runs/|openapi/|mirror/|\.github/|.*Requirements Engineer \(SysML v2\).*$|.*\.gpt\.md$)' changed.txt; then
            echo "changed=true" >> $GITHUB_OUTPUT
          else
            echo "changed=false" >> $GITHUB_OUTPUT
          fi

      - name: Ensure checklist updated when GPT-related changes occur
        if: steps.gpt_changed.outputs.changed == 'true'
        run: |
          if grep -q '^handoff/GPT-preview-checklist.md$' changed.txt; then
            echo "Checklist updated ✅"
          else
            echo "::error title=Missing checklist update::GPT-related changes detected but handoff/GPT-preview-checklist.md not updated."
            echo "Please preview, capture the last session context, and update the checklist."
            exit 1
          fi

What it does

Triggers on PRs that touch likely GPT-related paths.

If such files changed, it requires handoff/GPT-preview-checklist.md to be part of the diff; otherwise fails the job.

Tweak paths: and the regex in the grep -E if you want to narrow or expand the detection.

(Optional) Schema validation job

If you want to also validate the machine-readable handoff in CI:

.github/workflows/validate-handoff.yml
name: Validate Handoff Schema

on:
  pull_request:
    paths:
      - "handoff/**"

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node (for ajv-cli)
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install ajv-cli
        run: npm i -g ajv-cli@5

      - name: Validate JSON handoff
        run: |
          ajv validate \
            -s handoff/requirements-to-planner-architect.schema.json \
            -d handoff/requirements-to-planner-architect.json

      - name: Validate YAML handoff via yq → ajv
        uses: mikefarah/yq@v4
        with:
          cmd: yq -o=json handoff/requirements-to-planner-architect.yaml | ajv validate -s handoff/requirements-to-planner-architect.schema.json -d -
