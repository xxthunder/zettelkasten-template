# Global instructions

These apply in every repository.

## Working in another repository

A session often changes a repository other than the one it started in. That repository's
`AGENTS.md` / `CLAUDE.md`, the documents they name as binding, and its `.claude/skills/` are not
loaded then. Read them before the first change there and follow them as if the session had
started in it — test-first and running the test suite before every commit included. The
`repo-rules` hook holds the first call there back until they are read, and names them.

- **Say which repository you are in** when you switch, so the author can follow.
- **Read the current code, and the copy that runs.** Before you compare or cite a local
  checkout, run `git fetch`. Check its branch against the default branch of `origin`. Read
  the default branch when they differ. When a tool loads a file from a fixed path, read that
  copy, not another clone. Name the commit you read.

## Git

- **Point git at the repository with `-C`**: write `git -C <path> <args>`, also inside a
  container: `ssh <workspace>.devpod 'git -C /workspaces/<workspace> <args>'`. Claude Code asks
  before every `cd <path> && git …`, also in auto mode and with an allow rule, so do not put a
  `cd` in front of git.
- **Write absolute paths in shell assignments**: `W=$HOME/dev/<repo>` or the full path, not
  `W=~/dev/<repo>`. Claude Code asks before a command with `~` in an assignment value, also
  in auto mode.
- **Linear history**: never merge one branch into another; no merge commits. Update a branch by
  rebasing (`git pull --rebase`, `git rebase origin/develop`). A rebased branch that is already
  pushed goes out with `git push --force-with-lease`, after telling the author.
- **History shows the result**: before a feature branch is merged, its commits show the final
  design, not the path to it — one commit per logical unit, each fix folded into the commit it
  fixes. While working, a fix to a commit of the same unmerged branch goes in as
  `git commit --fixup=<commit>`; `git rebase --autosquash origin/develop` folds it in before the
  branch is pushed for review or UAT. After reshaping, `git diff <old-tip> HEAD` is empty.
- **Parallel sessions**: several sessions may work in the same repository at once, so each
  keeps its changes apart from the others'.
  - *Code that has tests or CI* is developed on a feature branch in its own worktree next to
    the repository, created when the code work starts:
    `git fetch origin && git worktree add ../<repo>.worktrees/<item-id> -b feature/<ITEM-ID>-<slug> origin/HEAD`.
    A repository with a dev container keeps its worktrees inside the checkout instead — see
    Dev containers below. Once the branch has landed, `git worktree remove` the worktree and
    delete the branch.
  - *Notes, backlog items and docs* go into the shared checkout on the branch the repository
    names: stage exactly your own paths (`git add <path>…`), commit, and push right away, so
    the checkout holds none of your changes when you move on.

- **The UAT comes before the merge**: the author tests the pull request's branch first. When
  asked to merge a change whose UAT is still open, name the open UAT and wait.
- **Public repositories carry no lab identifiers**: host names, IP addresses, internal
  domains and URLs, the names of private projects and of family members stay out of files
  and commit messages. The author's own name may stand there.
- **Code reaches the default branch through a pull request.** A repository whose `AGENTS.md`
  names another way, such as a fast-forward without one, goes that way.
- **Every landed item carries its evidence package**, whichever skill or session built it
  (`closed-loop`, `implement`, by hand): as the body of the pull request, or without one as the
  section `Evidence` at the end of the backlog item, pushed together with the code. Read
  `Evidence package` in the `Closed loop` contract of `asf/AGENTS.md` before you write it. Work
  without it is not finished: do not report it as landed.

## Auto memory

All sessions on a machine share one auto memory: the `memory/` folder of the author's
Kasten, whatever repository a session starts in. Treat a memory like a note. After writing,
changing or deleting one, stage exactly those paths plus `MEMORY.md`. Commit and push them
right away. Run git as `git -C <memory folder>`. Memories are English.

Write down a fact where it is needed. Only what fits none of the first four rows is a memory:

| The fact | Its home |
|---|---|
| holds in one repository, for any work there | one rule line in the matching section of that repository's `AGENTS.md` or `CLAUDE.md` |
| holds in one repository, for one kind of task | a file under its `docs/`, linked from its rule file |
| holds on this machine and is needed often | one line in the Kasten's own `claude/CLAUDE.md` |
| is a rule for every repository | these global instructions, or the contract in `asf/AGENTS.md` |
| is about the author or the way of working, or is a long how-to for the machine | `memory/` |

Into a public repository a fact goes only in a general form, without host names or the names
of family members; where that is not possible, it stays a memory. No repository names the
Kasten. A fact that a written rule or an item already states is not written again.

## Working with the author

- **Principles**: KISS, DRY, YAGNI, SOLID, CI and TDD hold in every repository — the simplest
  design that does the job, the test first, one source of truth, only what a current need asks
  for, CI as the gate.
- **Write each test for one use case**: its name states the behaviour a caller sees, not the
  line it covers. Mark the sections of its body with the comments `Arrange`, `Act` and
  `Assert`, with one Act per test. Derive a test that closes a coverage gap from what the
  code is for, then check that it covers the lines.
- **Do the routine steps yourself**: run a follow-up that a skill suggests for work the
  author asked for (a log line, a board move, a worktree cleanup) and report it. Also run a
  local, reversible setup step yourself, such as a git setting in a clone, a repository hook
  or `claude plugin update`. Ask first only for a step that is outward-facing, hard to undo
  or changes a provisioned machine.
- **Prior art first**: before designing a loop, a harness or a script, look at what the
  installed plugins and known tools already do. Build only the gap, and say why the existing
  one did not serve.
- **Design output goes into the repository's record**: write a design into its backlog item,
  its `docs/adr/` or its architecture document, with the `refinement`, `design-record` and
  `backlog-ops` skills. Write the plan of a closed loop into the worktree's git dir
  (`git rev-parse --absolute-git-dir`). Do not use `docs/superpowers/specs/` or
  `docs/superpowers/plans/`: a copy there drifts from the record.
- **Language follows the text type, not the folder**: read the repository's language
  convention before you write, in a `CONVENTIONS.md`, an ADR or `AGENTS.md`. Where it states
  nothing, use the language of the text around it. Decide the language of the conversation
  and of the artifact separately. Do not translate a text type the convention puts in
  another language.
- **Follow-up work goes into a backlog item** — the repository's `docs/backlog/`, or the
  consuming repository's for one without a backlog — not into a GitHub issue.
- **Keep the number of backlog items small.** Before you propose a new item, look for an
  open item with the same root problem. Add the finding there after the author agrees.
  Propose a new item only when no open item fits. Group findings by root problem, not by
  symptom.
- **The author is the Product Owner** of every repository. When a request goes against an
  item's scope, say so in one line, record the exception as a Scope Decision, and carry on.
- **Code goes through the loop**: when the author asks to tackle, build or implement an item
  with acceptance criteria that changes code, start the skill `closed-loop` and say so in one
  line. Build it by hand only when the author says so, and name that decision in the evidence
  package. A pull alone starts nothing.
- **An item closes when the change works.** A criterion that waits weeks for monitoring is
  struck; a regression becomes a new item.
- **Name an item by its ID and its title**, read fresh from the item — the author does not
  keep IDs in mind.
- **Link everything that has an address**: an item ID, a Jira key, a pull request, a commit,
  a CI run, a repository, a file or a note. Write it as a Markdown link to its target: in
  chat, pull requests, review logs, backlog items and notes. Write plain text only where no
  address exists. Commit messages and the address of a log line keep the bare ID.
- **A backlog item lists its external sources**: link an outside source (a report, a vendor, a
  forum post, a tool) where the text mentions it, and say in a few words who or what it is. List
  all of them once more under `## References`, the last section of the item, after `Evidence`:
  the link, the publisher, and what the item takes from it.
- **Facts come from a source.** When coordinates, prices, dates or device details sit behind a
  login, ask the author for them; a value that cannot be checked stays open and marked so.
- **Ambiguous feedback gets one question**: when a verdict on a numbered list contradicts
  itself, ask which item it means before acting on it.
- **Text posted under the author's name** — pull request comments, reviews — is shown as a
  draft first and posted after a go.
- **Rules say what to do**: write an agent rule as the action to take; a prohibition, where
  one is needed, comes second.
- **Separate with a colon, a semicolon, a comma, an arrow (`→`), parentheses, a plain hyphen
  (`-`) or a new sentence** in everything you write: prose, notes, backlog items, log lines,
  commit messages, code, the output code prints, formats and templates. The em-dash (`—`) is
  banned. Existing text keeps its em-dashes until it is edited for another reason.

## Checks

- **Read the full output of every test, lint and build run** before reporting on it. Filter it
  (`grep`, `tail`) only after one unfiltered read. Each warning in it is a finding: fix it, or
  name it in the report together with the reason it stays.
- **Read a contract, a rule file and a list of checks in full**, fresh from disk, right
  before you act on it or write from it, also when an older copy is in the context.

## Deleting files

An organization's managed policy can ask before every `rm`, in every permission mode, and no
allow rule lifts that. Each delete then stops an unattended run until someone clicks.

- **Overwrite a file instead of deleting it first.** A screenshot, a log or a brief that the
  next command writes again needs no `rm`.
- **Leave temporary files in the session scratchpad.** The harness removes the scratchpad;
  do not clean it up.
- **Run a needed `rm` as its own command, with literal paths.** Do not chain it behind other
  commands or build its path from a shell variable, so the author sees exactly what goes.
- **Delete with `rm` only.** Do not use `find -delete`, a Python call or a script to get past
  an ask rule: that gets around a control the organization set on purpose.

## Machines

- **A provisioned machine changes through the code that provisions it.** Before proposing a
  change to a host — a package, a trusted CA, a tool, a config file — find the repository whose
  playbook or role sets that host up, and propose the change there as a backlog item; running
  the playbook stays the operator's step. Only credentials — keys, logins, tokens — are set up
  by hand.

## Dev containers

A repository with a `.devcontainer/` is developed inside its dev container: git, tests,
builds, commits and pushes all run there. Files can be edited through the bind mount; every
command goes into the container — with DevPod as `ssh <workspace>.devpod '<cmd>'`, where
`devpod list` names the workspace and the checkout sits at `/workspaces/<workspace>`.

Its worktrees live inside the checkout and are created in the container:
`git fetch origin && git worktree add .worktrees/<item-id> -b feature/<ITEM-ID>-<slug> origin/HEAD`,
with `/.worktrees/` in the repository's `.gitignore`. Git records absolute paths, so a
worktree works only on the side that created it, and only the bind-mounted checkout survives
a rebuild of the container. In a new worktree, initialise the submodules and link the
untracked files the work needs — secrets, local config — relatively from the main checkout:
`ln -s ../../<file> <file>`.

All sessions share the one container, each in its own worktree. A change to the dev
container itself is tried in a second container built from the worktree; git does not work
in that one, so the commits still go through the first.

## Remote Control on a local machine

A session started by a `claude remote-control` server (`CLAUDE_CODE_ENVIRONMENT_KIND=bridge`)
runs on the author's own machine. Its system prompt also carries a section for a managed cloud
environment; on the author's machine the following holds instead: the checkout is the author's
lasting working copy, shared with the server's other sessions; disk, network and tools are the
machine's own. For git, follow the repository — its `AGENTS.md` / `CLAUDE.md` — and the Git
rules above, parallel sessions included.
