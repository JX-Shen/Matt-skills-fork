---
name: new-repo-scaffold
description: Set up a new project with your Working Philosophy, engineering-skill docs, a project charter, and a confirmed GitHub destination.
disable-model-invocation: true
argument-hint: "repo name, one-line project summary, optional GitHub owner, config directory, and visibility"
---

# New Repo Scaffold

Set up a new project with shared vocabulary and decision records from day one. Run the steps in the current directory. Finish the charter and publishing steps unless the user explicitly defers them.

## 0. Explore first

- Check `git status`, `git log`, and `git remote -v` if this directory is already a Git repository. Preserve existing history and remotes.
- Check for `AGENTS.md`, `CLAUDE.md`, `docs/agents/`, `CHARTER.md`, `GLOSSARY.md`, and `docs/adr/`. Resume from the first unfinished step.

## 1. Resolve the GitHub destination

- **Repository name and project summary.** Default the name to the current directory's basename. Ask for a one-line project summary if the user has not provided it.
- **Account.** Use the current `gh` configuration and environment. If the user supplies a different config directory, set `GH_CONFIG_DIR` for this run's GitHub commands. Run `gh api user --jq '{login, html_url}'` to identify the effective login and host. If reusing an existing `origin`, pass its GitHub hostname with `--hostname`. Resolve any lookup failure or mismatch with the login the user requested before proposing publication.
- **Owner and visibility.** Default to the authenticated user's personal namespace and a private repository. Accept a user-supplied owner (such as an organization) and visibility. If `origin` already exists, inspect its URL and the repository's visibility before proposing to reuse it.

Done when you can name the effective login, GitHub host, `owner/repo`, and visibility to confirm in step 5, or the user has deferred publication.

## 2. Set up the engineering skills

Have the user run `/setup-matt-pocock-skills` for an unfinished setup. Propose GitHub Issues and single-context domain docs when they fit the project. If the chosen tracker needs the GitHub remote you are about to create, defer this step until that remote is reachable in step 5.

Done when `AGENTS.md` or `CLAUDE.md` has the `## Agent skills` block, and `docs/agents/issue-tracker.md` and `docs/agents/domain.md` exist.

## 3. Stamp the Working Philosophy header

Prepend this fixed text verbatim to the very top of `AGENTS.md`, above `## Agent skills` if present. If the text is already there, keep a single copy.

```markdown
## Working Philosophy: Reduce entropy

Optimize for long-term coherence with minimal machinery.

Work from evidence, not assumption.
Keep state aligned with reality.
Make decisions explicit, not ceremonial.
Prefer compactness: fewer concepts, fewer states, fewer moving parts, fewer open loops.
Make every addition earn its entropy.
Prefer extra information over stacking context.
Keep rigor proportionate; excess constraint is abdication.
Name the threat each gate stops; remove the gate that cannot.
Give every refusal its reason and path forward.
Describe the desired state and the action.
Reserve prohibitions for hard boundaries.
Flag issues, inherited ones included.
Respect coherence, not precedent.
Before changing assumptions, rules, or structure: revisit the charter, name the alternative, record the rationale.
When authorities contradict, VERIFY WITH HUMAN.

Align.
Reproduce.
Slice.
Verify.
Record only what must survive.
```

Done when `AGENTS.md` opens with this header before anything else.

## 4. Interview the user and write the charter

Have the user run `/grill-with-docs` for a round-by-round interview about the project. Use the answers to write `CHARTER.md`, `GLOSSARY.md`, and a first ADR under `docs/adr/`.

Done when all three exist and the user has confirmed they capture the project.

## 5. Git init and push

Show the user the authenticated login, full GitHub destination (`host/owner/repo`), visibility, and whether you will create or reuse the repository. Ask for explicit confirmation to create or reuse that destination and push the local commits. Wait for an affirmative answer. If the user changes the account or destination, resolve it again and confirm the updated proposal.

1. Run `git init` if needed. For a new remote, run `GH_HOST="$host" gh repo create "$owner/$repo" "$visibility_flag" --source=. --remote=origin` using the confirmed configuration. `visibility_flag` is one of `--private`, `--public`, or `--internal`. If `origin` already exists, verify that its fetch and push URLs match the confirmed destination before using it. If creation fails partway through, check whether the remote repository was created before retrying.
2. Finish any deferred engineering-skill setup now that the remote is reachable. Use the same GitHub configuration for setup commands against that remote.
3. Stage the intended scaffold files and make one scaffold commit with `git commit -m "Initial project scaffolding: <one-line summary>"`. If that commit already exists, resume at the push.
4. Push the current branch to `origin`. For HTTPS, run `git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push -u origin HEAD` with the same GitHub environment so the push uses the confirmed account. For SSH, verify the SSH identity for the remote first, then run `git push -u origin HEAD`.

Done when `gh repo view "$host/$owner/$repo"` resolves the confirmed repository and the local branch tracks its pushed branch on `origin`.
