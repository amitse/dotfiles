# use-skill fallback: git cache

Reached only from `SKILL.md` Step 2. Keep Step 1's source, skill, and `--trust`; the review and **the approval** follow `SKILL.md` Step 3.

1. **Sync.** The cache is `<home>/.agent-skills-cache/<owner>/<repo>`, with shell-appropriate paths and quoting; `<ref>` defaults to `HEAD`.
   - Existing: `git -C <cache> fetch --depth 1 origin <ref>`, `git -C <cache> reset --hard FETCH_HEAD`, then `git -C <cache> clean -fd`.
   - New: `git clone --depth 1 https://github.com/<owner>/<repo>.git <cache>`, then fetch and reset to `<ref>` when it is not `HEAD`.
   - On failure, report it and stop, leaving stale files unread. Through sync and review, repo code (scripts, hooks, package managers) stays unrun.
2. **Match.** Pick the best `**/SKILL.md` in `<cache>` (within the subpath, if any) for the requested skill or topic; if none matches or the match is ambiguous, list the skills and stop. Pin the full SHA from `git -C <cache> rev-parse HEAD` for review and run.
3. **Review and approve.** Apply `SKILL.md` Step 3 to the checkout. The approval names the full SHA and notes that the skills.sh audit check did not run. With `--trust`, skip the prompt and say the audit check and review were skipped.
4. **Run.** Print `🌐 Using <skill> (git fallback): https://github.com/<owner>/<repo>/blob/<full-sha>/<path>`, then follow the matched `SKILL.md`, resolving delegated skills and referenced files from the same checkout first. Downloaded files stay in the cache; outputs go to the workspace.
