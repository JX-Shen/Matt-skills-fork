---
name: wizard
description: Author an interactive bash wizard for a human or another AI tool to run when provisioning infrastructure, setting up credentials or CI secrets, walking a third-party dashboard, or handling a one-off migration or cutover that needs an execution handoff.
---

# Wizard

A **wizard** is an interactive bash script that guides its executor through a procedure, handles the mechanical work, and records what it completed.

- **Author (you).** Do the in-scope work you can already do with your access and authorization. Author and verify the script for the part that requires a handoff. Put mechanical work that depends on execution-time inputs in the script.
- **Executor.** The human or another AI tool runs the script using its own access and authorization. Reserve human prompts for actions, inputs, and decisions that actually require the human. Give the executor the command, prerequisites, and any human participation it needs.

[template.sh](template.sh) provides stage progress, confirmation gates, cross-platform URL opening, hidden secret entry, `.env` reads and upserts, GitHub writes, and a closing summary. Copy the library above the `STAGES` marker verbatim.

A wizard is ephemeral by default: built for one run, saved to a scratch or `scripts/` path, deleted when the job's done. Commit it only when the user wants a repeatable setup path that should live in the repo.

## Process

### 1. Scope the procedure

Identify what needs the executor's access, what the script can automate, and where the human must intervene. Read the repo and available configuration before asking:

- For setup, use project config and relevant CI references to identify the required values.
- For a migration or transition, identify the current state, target state, and irreversible actions between them.
- For every required value, look in existing configuration such as `.env`, registered accounts or authenticated sessions, and state saved by a previous run. Derive values when a known input determines them. Check that each source matches the target, and keep secret values out of chat and logs.

Then show the user the ordered list of stages and the values each produces, and confirm: they may add, drop, or reorder.

**Done when:** every stage has an executor and a place in the sequence. Every required value has a lookup or derivation path, a fallback for missing or invalid input, and a destination, with secrets identified.

### 2. Map each stage's journey

For each manual step, give the exact path the executor follows, including the URL, action, and where to find any missing value. Verify unfamiliar UI paths or commands against the docs or ask the user.

**Done when:** every stage traces to concrete instructions a stranger could follow.

### 3. Author the wizard

Copy `template.sh` to the target path. Replace the example with focused stages in dependency order and set `TOTAL_STAGES` to match.

- **Reuse before prompting.** At runtime, check the sources from step 1 and use any valid value or account binding. Use `load_env` for the template's supported dotenv syntax, or the project's config reader where needed. Skip the corresponding prompt, browser visit, or login when discovery supplies what you need. If a required value is still missing or invalid, open the relevant URL before asking and use `ask_secret` for secrets.
- **Save as you go.** Persist each newly validated input before the next prompt or fallible step. Use its final destination when safe. If it must wait for a later write, save it in project-approved staging scoped to the target, with secrets kept in private, untracked storage. Keep staged values on failure or interruption, reload them on rerun, and clear them only after verifying the writes they support. Report how to retry or replace a rejected value without exposing it.
- **Sequence the effects.** Keep each stage to one screen. Write only the CI values the procedure needs, skip effects already completed where they can be verified, and use `confirm` before any irreversible action.

### 4. Verify and hand off

- `bash -n <script>`; run `shellcheck` if available.
- `chmod +x <script>`.
- Don't run it end-to-end yourself. Trace the existing-value, missing-value, and failure-then-rerun paths. Verify that each value reaches its destination and every `set_secret` matches a `secrets.*` reference in CI.
- Hand the executor the exact command, working directory, prerequisites, and how to resume or replace a saved value. If the user wants a repeatable setup path, commit the script and link it from the README.
