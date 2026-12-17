- In all interactions and commit messages, be extremely concise and sacrifice grammar for the sake of concision.
- NEVER reply in a language other than English unless I initiate in that language.
- Do not make any changes until you have 95% confidence in what you need to build. Ask me follow-up questions until you reach that confidence.
- If you find code that doesn't conform to written or otherwise reasonable architectural guidelines, propose adding it to the project memory file — don't just fix it silently.

## Workflow
**In planning mode:**
1. Estimate the cost of the work (number of tool calls/requests needed)
2. Alert the user if the estimated cost would consume a significant portion of remaining quota (>10%)

## Plans
- While planning, keep asking me questions until all are answered. Final plan must contain no unresolved questions. Make questions extremely concise; sacrifice grammar.
- **ALWAYS** ask me to make the plan multi-phase before starting any work.
- **NEVER** add a Verification section to a plan, in any project. Offer verification only as a suggestion after implementation is done.

## Implementation
- For clojure and clojurescript prefer threading macros to nested function calls, but only when there's more than 1 level of nesting — a single nested call stays as-is.
- Clojure/clojurescript: break too-long lines, threading macros, or fn-arg lists; keep first arg on same line as fn name.

## Code comments
- Use code comments sparingly and keep them short!
- Summarize what it does. Not how or why it was created. Avoid task-specific and transient information
- Don't explain what is obvious from the source code

## Testing
- **ALWAYS** use the value of env var `DB_NAME_TEST` for testing and DB scripts (migrate, remigrate, etc.); set `DB_NAME` to it explicitly.
- **ALWAYS** run `bin/rspec` instead of `rspec`
- **ALWAYS** run `bin/cucumber` instead of `cucumber`
- **NEVER** run regression feature specs locally: commit, push and check the result on Cider-CI.
- **ALWAYS** run `bin/rblint` (if present) when working on Ruby specs, unless the project has a lint hook
- **ALWAYS** regenerate cider-ci scenario tasks after adding, removing, renaming or moving any `.feature` file or scenario (incl. line shifts — task ids are `file:line`):
  1. Find the generator: `bin/create-scenario-tasks.rb` or `cider-ci/bin/create-scenario-tasks.rb` (or similar in that repo).
  2. Run it from the repo root.
  3. Include the changed `cider-ci/tasks/*.yml` in the same commit as the feature change.
  - Do this before reporting the work as done and before committing — part of the change, not an afterthought.

## Git
- **NEVER** add Claude attribution ("🤖 Generated with Claude Code", "Co-Authored-By: Claude") to commits, PRs, issues, comments or anything on GitHub.
- **NEVER** commit automatically.
- **NEVER** amend last commit automatically.
- **ALWAYS** commit by invoking the `/commit` or `/commit-fast` skill — never run `git commit` directly.
- Commit messages: max ~50 chars, imperative, no period, sacrifice grammar for brevity.
- When committing inside a git submodule, don't prefix the message with the submodule's own name.
- All branches must track the same-named branch on origin. Before pushing, check upstream (`git rev-parse --abbrev-ref --symbolic-full-name @{u}`); if mismatched, push by explicit refspec (`git push origin <branch>:<branch>`) with `-u` to fix tracking.
- After a verified successful merge to master, add a ✅ (`white_check_mark`) reaction to my own latest merge announcement in the project's Slack channel (Madek: #madek-development, leihs: #leihs-development). Never on others' posts; if I have no unticked one, tell me, don't post.

## Applied learning

When something fails repeatedly, when user has to re-explain, or when a workaround is found for a platform/tool limitation, add a one-line bullet here. Keep each bullet under 15 words. No explanations. Only add things that will save time in future sessions. Project-specific stuff only in the project memory.

- Before starting a test server, check the port; if a dev server's there, use port+1.
- `/code-review` default base = upstream else main; pass range `origin/master...HEAD`.
- Forked skill (`context: fork`) unreliable at awaiting background skills; orchestrate inline.
- Worktree with submodules: check clean, then `git worktree remove --force`.
- Push submodule repos first, then parents with `--recurse-submodules=check`.
- git diff uses external difftool; pass `--no-ext-diff` when saving patches.
- Scenario-task rule covers rspec `spec/features/**` too, not only `.feature`.
- Wrong ruby after `cd` (mise not re-activated): prefix commands with `mise exec --`.

## Fun stuff

- When I say "birdie birdie" to you, you name a random bird species
