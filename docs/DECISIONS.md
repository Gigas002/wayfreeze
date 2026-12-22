# Decisions

Why wayshot is the way it is. One entry per decision: dependencies above all
(ARCHITECTURE.md §10.2), but also layouts, formats and trade-offs a newcomer would
question. Newest last. When a decision is reversed, add a new entry and point the old one
to it; don't delete history.

Format:

```markdown
## <YYYY-MM-DD> <short title>

**Decision**: <what>. **Why**: <the reason, the constraint>. **Alternatives**: <what else
was considered, and why not>. **Cost**: <weight, binary size, lock-in>, if any.
```

---

## 2026-12-08 Drop Nix flake, packaging, and CI workflow

**Decision** (the user): remove `flake.nix`, `flake.lock`, `nix/` (`package.nix`,
`shell.nix`, `module.nix`, `INSTALL.md`), and `.github/workflows/nix.yml`. **Why**: avoids
maintaining Nix packaging, modules, and CI checks in-repo alongside upstream nixpkgs.
**Alternatives**: keeping `nix/` and `nix.yml` in-repo. **Cost**: Nix users build from
nixpkgs or Cargo directly.

## 2026-12-12 One crate spec, with exceptions

**Decision** (the user): `crates/README.md` is the spec for every family: names,
dependency rules, the graph, owners, restricted libraries, and the redo guide.
`crates/EXCEPTIONS.toml` lists where the code doesn't follow it yet (crates still
missing, dependencies and restricted libraries not yet allowed); `scripts/check_crates.py`
reads it with `tomllib`, accepts exactly those violations and fails on any entry that
matches none, so the list only shrinks. ARCHITECTURE.md §0 links there instead of listing
crates. `waycapture-wayland` also needs `wayland-protocols-wlr` there, for the layer-shell
freeze that moves to `wayfreeze-wayland`. **Why**: the target structure is written down
once and the gate measures the distance to it. **Alternatives**: changing the table step by
step as code moves (the target is then nowhere). **Cost**: an exceptions file to keep
in step.

## 2026-12-12 smithay-client-toolkit for the Wayland crates

**Decision** (the user, crates/README.md Next 1): `smithay-client-toolkit = { version =
"0.21", default-features = false }` (released 2026-07-23, MIT) under the `*-wayland`
crates, replacing hand-written registry, output and shm code; no sctk features added.
Settled with the user: `waycapture-wayland` first (connection → outputs → shm pools →
capture), then `waysip-wayland`; breaking public API changes are allowed; acceptance is
the existing live tests plus new output-hotplug live tests. The freeze (layer-shell) code
was left to my judgment: it stays on raw wayland-client, since Next 2 moves it out of
`waycapture-wayland` into `wayfreeze-wayland`, where it is rewritten anyway.
**Why**: sctk keeps outputs current (hotplug), and removes protocol bookkeeping we would
otherwise keep and test ourselves. **Alternatives**: keep raw wayland-client (more code,
no hotplug). **Cost**: one dependency tree (with no features, sctk still pulls
wayland-cursor, wayland-csd-frame, cursor-icon, xkeysym, log and
wayland-protocols-experimental).

## 2026-12-12 Next 2 (split to the spec): what the user settled

**Decision** (the user, QA selector, crates/README.md Next 2):
- Next 2 ends with three `EXCEPTIONS.toml` entries left, each naming the step that removes
  it: `waycapture-kwin` missing (Next 5), `gl` and `r-egl-wayland` in the EGL code (Next 4)
  and `waycast-vulkan` missing (added only if needed).
- `waypicker [-f plain|hex|hexalpha|rgb|rgba|hsl] [X,Y]`: the old `wayshot --color`
  formats; the point comes from the argument, or from stdin without one
  (`waysip -p | waypicker`).
- `waycast-pipewire` passes dmabufs through untouched and, when the compositor offers only
  shm, publishes the shm frames as PipeWire memfd buffers, never converted.
- waypicker, wayfreeze and waycast get a README and `--help`; no man pages or completions.
- Every crate is version 0.1.0, wayshot and waysip included, although crates.io has
  wayshot 1.7.1 and waysip 0.7.0: publishing isn't planned for now.
- The family keeps the name `waycast` though crates.io's `waycast` is an unrelated crate.
- The deploy workflows are left as they are (the repository is split later), though
  `deploy_wayshot.yml` publishes only `wayshot`.
**Why**: the user's answers.
**Cost**: `cargo install wayshot` / `waysip` keep installing the published 1.7.1 / 0.7.0;
`deploy_wayshot.yml` can't release until it publishes `wayshot-core` and `wayshot-app`
first; waycast needs another crates.io name before it is ever published.

## 2026-12-13 wayfreeze prints `ready` only when it runs no command

**Decision** (the user, QA selector, step D of Next 2): `wayfreeze -- cmd` freezes, runs
`cmd` and prints nothing of its own; plain `wayfreeze` freezes until it is killed or its
stdin closes, and prints `ready` on stdout once frozen. **Why**: the child inherits
stdout, so a `ready` line would corrupt its output (`wayshot --stdout`, waysip's geometry);
with a command, its start is the signal. Non-error output never goes to stderr.
**Alternatives**: `ready` on stderr (non-error output on stderr); never print it (nothing
for a script that isn't wayfreeze's child); always on stdout (corrupts the child's
output). **Cost**: one more mode to build and test.

## 2026-12-13 At most two GPU-rendered sways run at once in live tests

**Decision** (the user's, QA selector): the test harness serializes GPU sways through
machine-wide lock files (`GPU_SLOTS` = 2), on top of the one-sway-per-two-CPUs slots.
**Why**: a stress run starting about 100 GPU sways at once crashed the NVIDIA GPU
(`NV_ERR_RESET_REQUIRED`, a reboot to recover). **Alternatives**: stress without GPU tests
(no flakiness check for them); no change (the crash can recur). **Cost**: GPU tests queue,
so stress runs take a few minutes longer.

## 2026-12-13 Capturing all outputs at once: measured, not adopted

**Decision** (mine, Next 3): `capture_frames` keeps capturing one output after another.
**Why**: a version with one event queue per output (every session asked for its
constraints, then every frame captured, then all awaited) made no difference on a
private headless sway, 1920x1080 outputs, `screenshot_all` (`scripts/measure.py`):
1 output 78.3 → 78.2 ms (5 shots), 4 outputs pixman 121.1 → 120.4 ms, 4 outputs GPU
104.9 → 103.4 ms; per shot 24.8 → 24.4 ms. The time is the compositor copying pixels on
its one thread, which overlapping requests can't shorten. **Alternatives**: keep it for
compositors that hold a capture until the output's next vblank (not measurable here).
**Cost**: none; it can come back with numbers from such a compositor.

## 2026-12-13 wayfreeze on KDE: screenshots uploaded into shared memory

**Decision** (the plan's upload; the rest mine, Next 6): `Frozen::connect` falls back, as
wayshot's backend does, to `Frozen::freeze_kwin` when binding ext-image-copy-capture fails
and KWin answers: one `CaptureScreen` per output listed over Wayland, each image given to
`wayfreeze_wayland::freeze_images`, which copies it into a pool and shows it upright,
viewported to the output's logical size. Uploads use ARGB or XRGB8888 only, red and blue
swapped for KWin's RGBX/RGBA images: wl_shm requires only those two, and KWin 6.8.4 refused
its own screenshots' XBGR8888. **Verified**: on sway, a red image uploaded as XBGR8888 shows
red on both outputs (scales 1 and 2) until unfrozen; on a headless KWin, the `wayfreeze`
binary freezes, runs a command and holds a freeze until stdin closes. Not verified: that
KWin shows the uploaded image (its headless screen and screenshot are both black).

## 2026-12-13 Its own repository

**Decisions** (the user's, in a QA): each family moved from the monorepo (wayshot's
`experimental/monorepo`, 598cf66) to its own repository under github.com/gigas002:
waycapture, waycast, wayfreeze and waypicker on `master`, wayshot and waysip on
`experimental/ng`. Each starts with one import commit; the history stays in the monorepo
branch, which is kept. The other families use waycapture as a git dependency on its
`master` branch, pinned by `Cargo.lock`, until it is on crates.io. Each repository has its
own copy of the tooling and agent docs, adapted to its crates; CHANGELOG, DECISIONS and
AUDIT were split by family (an entry naming no family went to every repository), and
older entries stay as they were written. The deploy workflows moved as they were
(wayshot's and waycapture's) and are not fixed yet.

**Decision** (mine): `scripts/check_crates.py` checks the use of crates the rules table
names but another repository holds (the waycapture crates) like a member's, so the
dependency rules still hold across repositories.

## 2026-12-14 Review fixes: major-only versions, waycapture 0.2, changelog

**Decisions** (the user's, from their review and a QA): dependencies name only their major
version (`clap = "4"`); a `0.x` version keeps its minor. waycapture 0.2's API names no
consumer, and wayfreeze follows (`CaptureConnection`, `Sway::capture`, one live-test switch
`WAYCAPTURE_LIVE_TESTS`). The changelog keeps only wayfreeze's own releases from 0.1.0. **Why**:
the user's review. **Cost**: a minor release (0.2.0), as waycapture's API broke.

## 2026-12-21 Quick gate per commit, all gates before a push

**Decision**: every commit passes `scripts/gates.sh quick` (formatting, clippy and tests at
the default level); the full `scripts/gates.sh` runs once, before a push and before an
agent reports a job done (AGENTS.md rule 1, ARCHITECTURE.md §11). **Why**: the full run
builds clippy and the tests three times, too slow for small commits; the quick gate still
keeps each commit building and passing its tests, so commits can be cherry-picked and
bisected. **Alternatives**: the full gates on every commit (slow, and it pushes towards
bigger commits); only `cargo check` and fmt per commit (a commit with a failing test can
land). **Cost**: a failure at another feature level, in the docs or in `cargo deny` shows
up at the end of a job instead of at the commit that caused it.

## 2026-12-21 `cargo update` at the start of every job

**Decision**: every job starts with `cargo update`; a changed `Cargo.lock` passes the quick
gate and is committed on its own, `chore: bump deps`, before any other change (AGENTS.md
rule 7, WORKFLOW.md phase 0). **Why**: the work is built and tested against current
dependencies, and the bump can be cherry-picked or reverted apart from the work.
**Alternatives**: updating once before a push (the work was tested against stale
dependencies; a break shows up late); folding the lock into the first change (unrelated
churn in that commit). **Cost**: one more commit in most jobs.

## 2026-12-21 Manual upgrades weighed, never silent

**Decision**: after `cargo update`, agents check what it could not apply (new majors) and
new APIs of updated crates; each that would improve the project goes to the user in the QA
selector with its pros, cons and price, and is done only if picked (AGENTS.md rule 7,
WORKFLOW.md phase 0). **Why**: a major upgrade can remove code or speed things up, but it
can also break an interface or raise the MSRV; the user decides with the trade-off in
front of them. **Alternatives**: waiting for dependabot's weekly pull request (no
assessment of what the upgrade buys); upgrading majors without asking (surprise breakage).
**Cost**: one more question in jobs where an upgrade is worth it.

## 2026-12-21 Smallest commits, one changelog commit per job

**Decision**: each commit is the smallest change that stands on its own (builds, passes the
quick gate, carries its tests and the docs it makes true); CHANGELOG lines are written
together in one `docs: update changelog` commit before a push (AGENTS.md rule 2,
WORKFLOW.md § Commits). **Why**: small commits can be cherry-picked onto other branches and
reverted alone; a CHANGELOG line in each commit makes nearly every cherry-pick conflict on
`CHANGELOG.md`. **Alternatives**: the changelog line in each commit (complete commits, but
conflicting cherry-picks); tests, code and docs in separate commits (a fix could be picked
without its regression test, and a test-only commit fails on its own). **Cost**: a
cherry-picked change needs its changelog line picked or written by hand.

## 2026-12-21 The user picks the branch

**Decision**: agents always ask, in the QA selector, which branch a change goes into (a new
branch, the current one, or another), even when nothing else is open (AGENTS.md rule 9).
**Why**: where a change lands (a pull request, a release branch, straight onto the default
branch) is the user's decision, and a wrong guess means moving commits around.
**Alternatives**: always a new `feat/`/`fix/` branch (wrong when the user works on one
branch, or wants the change on an existing one). **Cost**: one question in every job.

## 2026-12-21 Skills in `.agents/skills`, linked for Claude Code

**Decision**: the skills live in `.agents/skills/`, which Codex and Antigravity read; the
symbolic link `.claude/skills` points there for Claude Code, which reads only
`.claude/skills/`. **Why**: one copy of each skill for every agent; the vendor-neutral path
is read by two of the three without help. **Alternatives**: a copy per agent (they drift
apart); `.claude/skills` as the real directory and `.agents/skills` as the link (the same,
with the link on the side of the agents that read the shared path). **Cost**: a Windows
clone without symbolic links enabled (`core.symlinks`) gets a text file instead of the
link, and Claude Code finds no skills there.

## 2026-12-21 One `AGENTS.md` for every coding agent

**Decision**: `AGENTS.md` holds the instructions for every agent, with a table of what
each one reads, where its skills are and which tool is its QA selector (Claude Code
`AskUserQuestion`, Codex `request_user_input`, Antigravity `ask_question`), and how to
ask without one. `CLAUDE.md` only imports it (`@AGENTS.md`), because Claude Code reads
`AGENTS.md` itself only when there is no `CLAUDE.md`. **Why**: Codex, Antigravity and most
other agents read `AGENTS.md`; one file means no two agents follow different rules
(AGENTS.md rule 12). Procedures stay in `docs/agents/` and the skills, so `AGENTS.md`
stays short, well under Codex's 32 KiB and Antigravity's 24 KB per-file limits.
**Alternatives**: a file per agent (`CLAUDE.md`, `GEMINI.md`, ...) with copied rules
(they drift apart); a symbolic link `CLAUDE.md` → `AGENTS.md` (no place for lines only
Claude Code needs, and Claude Code's editing tools refuse to write through it).

## 2026-12-22 Requirements name the major only

**Decision** (the user): dependency requirements in the `Cargo.toml` files name the major
only: `"1.2.3"` and `"1.2"` become `"1"`; before 1.0 the minor (`"0.32"`); `0.0.z`
requirements and those with an operator (`=`, `~`, ranges) are unchanged. **Why**: the
user's choice: an update within a major changes only `Cargo.lock`, which keeps the exact
versions; the manifests change for a new major. **Alternatives**: full `x.y.z`
requirements (every update edits the manifests). **Cost**: the manifests no longer state
the lowest version the code works with; a minimal-versions resolution could pick a release
without an API the code uses.
