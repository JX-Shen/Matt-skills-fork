## What it does

`wizard` generates an interactive bash script to set up third-party services or carry out a one-off migration or cutover. The script uses existing configuration and sign-ins before asking for missing information. If the run stops partway through, it keeps the values it already collected for the next run.

The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) handles the work it can already do and writes the script for the rest. You or another AI tool execute it. The script automates the work it can do with the executor's access and asks you to step in when a sign-in, a missing value, or an approval requires you. The author hands over the exact command and where to run it.

## When to reach for it

You can type `/wizard`, and the agent can also reach for it when a procedure needs an execution handoff, such as a dashboard only you can access.

Reach for it when the next thing blocking you is a trip through a dashboard:

| Situation | What the wizard does |
| --- | --- |
| A new dev needs six services configured before the app boots | Opens each dashboard in order, captures the keys, writes them to `.env` and CI |
| A one-off migration needs switches flipped in a specific order | Sequences the irreversible steps behind confirmation gates |
| A project has to move from state A to state B once | Walks the transition and reports what it could not do |
| You are about to write those steps into a README | Writes an executable version instead, which fails visibly when a step goes stale |

Don't reach for it to *decide* what to build; for that, [grill-with-docs](https://aihero.dev/skills-grill-with-docs) and [to-spec](https://aihero.dev/skills-to-spec) are the tools.

## Prerequisites

None to generate one. The wizard it writes runs on bash, and uses `gh` when a stage sets a GitHub secret or variable. If `gh` is missing or not authenticated, the run does not fail. That stage shows a warning, and the closing summary tells you what to set by hand.

## Stages

A **stage** is one focused task on one screen. Before writing the script, the author shows you the order of the stages and the values each needs. A stage can resolve inputs and do its work automatically, or give you a precise dashboard path for an action that requires your access.

The author identifies where each value belongs.

| Destination | When |
| --- | --- |
| `.env` only | Local dev needs it, CI doesn't |
| GitHub secret | CI reads it, and it's sensitive |
| GitHub variable | CI reads it, and it's public |
| Both `.env` and a secret | Local dev and CI both need it |
| Nowhere | The stage is a pure action: a switch flipped, a plan upgraded |

## Ephemeral by default

| What you have | What to do with the script |
| --- | --- |
| A one-off migration, a personal setup, a transition you'll never repeat | Save it to a scratch or `scripts/` path, run it, delete it |
| A setup path the next person on the repo will also need | Commit it and link it from the README, so they run the script instead of re-asking an agent |

## Common questions

**Do my API keys end up in the model's context?**

Enter keys in the wizard's hidden terminal prompt. The script keeps newly collected keys in their intended destination or in private staging until it verifies the destination write. When another AI tool executes the wizard, use a terminal it lets you control for secret entry. Pasting a key into chat puts it in the [context](https://www.aihero.dev/ai-coding-dictionary/context).

**Can I go back and fix a value I mistyped?**

If the wizard rejects a value, follow its retry instructions. For a mistake you notice later, stop the run and follow the handoff instructions to replace that value before rerunning. The wizard reuses the other values it already saved.

**Does it know what I've already set up?**

It looks for values in sources the executor can access, such as `.env`, a registered account, or values saved on a previous run. It can also derive a value from one it already has. If it finds a usable value for the selected target, it skips the corresponding question and dashboard visit.

**Where does it sit in the workflow, after grilling and the spec?**

Nowhere in particular. It's a standalone, not a chain step. The common guess is `/grill-with-docs → /to-spec → /wizard`, and that sequence is fine, but the trigger is a manual procedure showing up, which can happen at any point: before you start, mid-build, or long after ship. It also works as a discovery tool. Scoping finds the hidden prerequisites of a task, like the three API keys you hadn't thought about, before you commit to the work.

**Does it work outside Claude Code?**

The script does. It's plain bash, and it runs the same whatever [harness](https://www.aihero.dev/ai-coding-dictionary/harness) generated it. The skill itself is model-invoked, so it's listed everywhere: type `/wizard` in Claude Code or `$wizard` in Codex, or just describe the setup you're stuck on. Being model-invoked also keeps it clear of [#693](https://github.com/mattpocock/skills/issues/693), where Claude's desktop and web apps drop *user-invoked* skills from the [model](https://www.aihero.dev/ai-coding-dictionary/model)'s listing and report them as not installed.

**Didn't this used to be user-invoked?**

It did. It's now model-invoked, so the agent reaches for it unprompted when it hits a step you have to take. Nothing you could do before stopped working. Model invocation lets the agent call the skill as well as you, so `/wizard` behaves as it did. The change fixes one failure. Before, an agent that hit a credentials wall mid-build dumped six numbered steps into the chat for you to follow by hand. Now it writes a wizard.

**It used to be in `in-progress/`. Where is it now?**

`engineering/`, as of v1.2. It graduated out of the beta bucket and now ships in the plugin, so it arrives with the rest of the promoted set rather than needing an individual install. Its behaviour didn't change on graduation.

## It's working if

- You're shown an ordered list of stages, and the values each one produces, and asked to confirm, before any script exists.
- A saved value or registered account skips the corresponding prompt or login. If a value has to come from a dashboard, the wizard opens it before asking.
- Secrets are typed blind. Nothing sensitive echoes into your scrollback.
- Each stage fits one screen. Nothing you still need has scrolled away.
- After a failure or Ctrl-C, rerunning the same command reuses the values you already entered, including values staged for a write that still needs to succeed.
- The final screen lists what it wrote, and separately lists what it couldn't do and you have to finish by hand.

## Where it fits

`wizard` is a standalone skill you can use whenever a procedure needs an execution handoff. It pairs with [implement](https://aihero.dev/skills-implement) when a feature needs credentials or a cutover. For configuring this skill set in a repo, use [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills). For the full skill map, see [ask-matt](https://aihero.dev/skills-ask-matt).
