# Trim: the weekly run

Goal: agents start lighter and follow the rules. Net words go down: a proposal may add a line only if it deletes more; a check that stops a repeated mistake is the one exception. Rule files, memory indexes and memory files change only with an approval given in this chat; handoffs, dead paths and the map are fixed in step 2 without asking. One project per run: the one named, else the folder it starts in. Find its parts yourself, never from a fixed list: every folder under the root, or named by its entry and handoffs, that has its own entry file, handoff or git repository. Skip dot-folders and dependency or build folders (`node_modules`, `vendor`, `dist`), and do not look inside a part already found. A `RAPTOR.md` in the root may list or narrow the files to check; it never widens the scope or overrides the rules in SKILL.md.

## 1. Measure
`wc -w` of everything an agent loads at chat start: global rules and their imports, the memory index, the project's entry chain and its handoffs. Report before → after this run. For files tracked in git, compare with 7 days ago (`c=$(git rev-list -1 --before='7 days ago' HEAD)`, then if `c` is not empty `git show $c:<path from repo root> | wc -w`) and name the file that grew the most.

## 2. Fix without asking
- Handoffs over 30 lines: keep live work, blockers and the next step; drop finished history.
- Inside the project root, outside dot-folders: empty folders and untracked `*.bak`, `* copy*`, `*.old` files that no file in the scope and no scheduled job mentions: to the Trash. `archive*` and `backup*` may be someone's only backup: propose those. Anything else that looks dead is a proposal.
- Paths in handoffs and the map that `test -e` says are gone: point to the new location if one obvious match exists, else remove the path.
- The map: each card says what its rule says. Parse it before and after. A part found in step 1's search with no card, or a card whose part is gone, is a proposal.

## 3. Check the rules are followed
- **Sessions since the last run:** the same correction given twice, the same files read only to orient, failed or denied tool calls, the wrong skill or agent used, a method redone by hand that a skill covers. Cite session and excerpt.
- **Evidence the rules leave:** a model-per-task rule against the subagent log; a branch rule against `git for-each-ref --format='%(committerdate:short) %(refname:short)' refs/remotes`; the same entry twice in a week in a `cases.md`.
- **Safety the setup relies on:** report, never fix: tracked files that look like keys, found by name or with `git grep -lI` on key patterns (file names only, never `-n` or `-o`; never open `.env*`, credentials or key files); repositories with no remote, or commits not pushed for more than a day; folders the person keeps outside git that no backup the setup names covers.
- A rule broken every week is not working: it needs a check, not louder words. A rule nobody can check and nobody broke in a month is a cut candidate.

## 4. Propose
At most 5 numbered proposals, ranked by what they fix, then words saved, then risk. Each: file, current text, new text, why, with the evidence. Fix each at the right layer: a correction given twice becomes a **check**, not another rule: the agent runs it on its own result before delivering, a script when a machine can tell, else one yes/no line in its contract. The proposal carries the proof: the check fails on the real case and passes on the fixed one, both run on copies. Only what no check can catch becomes a rule, where the task already reads; the same rule in two places becomes one; a skill that misfires gets a sharper description; a big doc loaded every chat for few tasks moves behind a route. Anything that would change who or what may be sent, spent, published or accessed is flagged **AUTHORITY** and only reported, never applied by raptor. The owner answers "apply 1, 3"; apply exactly those.

## Report
Three lines: words loaded at start (before → after), what was removed (every path), what is not being followed. Then the proposals. A clean week gets one line; never invent proposals to fill five. Unattended (a scheduled run), do steps 1 to 3 and leave the proposals in the report for the owner's next chat.
