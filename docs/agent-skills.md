# Project-local agent skills

## Use in Zed

Start a new Zed Agent conversation after installation so the skill catalog can
refresh. Skills are found at `.agents/skills/<name>/SKILL.md`; they are development
instructions, not runtime application features or separate registered agents.
They are installed locally and are not committed to this repository (see
[Source of truth and updates](#source-of-truth-and-updates)).

Invoke `/mnemonic-evaluator` to review a supplied word, reading, meaning,
candidate mnemonic, and learner objective. For example, ask it to assess a
synthetic Japanese sound-and-meaning cue for a French-speaking learner. It
returns an evidence-backed heuristic review, not proof of memory improvement
or permission to approve/save an Anki note.

Use `/git-workflow` for planning or preparing focused Conventional Commits, and
`/documentation` for project documentation. Implementation requests do not
authorize commits or pushes. The feature-branch and identity rules in
[`AGENTS.md`](../AGENTS.md) still apply.

## Installed collection

The recommended local installation includes these canonical skills from
`portable-agent-kit`:

- `mnemonic-evaluator`
- `git-workflow`
- `documentation`
- `rust-tdd`
- `asus-keyboard-backlight-discovery`
- `dreamcast-hardware`
- `kos-build-environment`
- `kos-deploy-debug`
- `kos-ports-integration`

Select skills by task, not just availability. The Rust, ASUS, and Dreamcast/KOS
skills do not apply to ordinary Kotlin/Compose changes. Installing them grants
no tool permissions and performs no hardware operations. Agent profiles from
the kit's `agents/` directory are not included by the skill installer.

## Source of truth and updates

Author and review skills in `portable-agent-kit/skills/`; never edit an
installed skill as a separate source. Synthetic behavioral evaluation scenarios
live in the kit's `evals/skills/`; structural validation does not execute those
scenarios.

`.agents/` is ignored by Git: each developer installs the skills locally. With
this project checked out beside `portable-agent-kit`, run these commands **from
the `portable-agent-kit` root** to link the collection:

```sh
python3 scripts/install_skills.py --link --all --destination ../anki_mnemotic/.agents/skills --dry-run
python3 scripts/install_skills.py --link --all --destination ../anki_mnemotic/.agents/skills
```

Links are relative symlinks to the kit, so skills stay current without
reinstalling. They follow whatever is checked out in the kit, including
uncommitted changes, and break if either checkout is moved; rerun the installer
after moving one. To replace existing copies with links, add `--replace`: a copy
that differs from the kit is first backed up under
`.agents/.skills-skill-backups/`. Inspect backups before deleting anything; do
not put private references or learner notes into skills.

Where symlinks are unavailable, omit `--link` to install copies instead. Copies
do not synchronize: update them with `--replace` after previewing with
`--dry-run`.

## Application boundary

The evaluator supports review and quality-test design. It does not add language
profiles, evaluate generations inside the app, call Ollama/AnkiConnect, or write
notes. Application input contracts, synthetic benchmarks, and release criteria
remain in this repository; see the
[Japanese mnemonic delivery plan](japanese-mnemonics-plan.md).
