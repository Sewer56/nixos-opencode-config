Commit the requested scope or, by default, this session's work.
Use existing context. Don't delegate, switch agents or change models.

# Rules

{{ file="./rules/commit-message.md" git-binary="{{arg:git-binary}}" }}

Use ordinary words, concrete nouns and direct verbs.
Prefer natural, readable wording over maximum compression.

# Process
1. Inspect `{{arg:git-binary}} status`, `{{arg:git-binary}} diff`, `{{arg:git-binary}} diff --check`, and recent commits in parallel.
2. Match the scope to changed paths and hunks. If no session changes match and no scope was specified, use unstaged changes.
   Exclude unrelated work, secrets, workflow evidence and generated artifacts (`artifact/`, `artifacts/`, `PROMPT-*.md`, review ledgers, build outputs).
3. Stage explicit paths or hunks per logical change. Never use blanket `{{arg:git-binary}} add -A` or `{{arg:git-binary}} add .`.
4. Re-read the staged diff, then run the message tidy pass above to draft, refine, and commit.
5. Run `{{arg:git-binary}} status` to confirm and report what remains.

# Safety
- Never push, `{{arg:git-binary}} reset --hard`, `{{arg:git-binary}} clean`, or `{{arg:git-binary}} commit --no-verify` unless the user explicitly requested that exact operation.
- Do not create empty commits, commit suspected secrets, or commit inside a dirty submodule unless the user explicitly requested that exact operation.
- If hooks fail or modify files, fix the result and create a NEW commit; do not amend a failed one.
- Stop with `NEEDS_INPUT` for suspected secrets, unresolved conflicts, a dirty submodule that must be committed first, or ambiguous unrelated changes.

# Output
Report each resulting commit as `<hash> <first line>`, the number of files committed, and the remaining-changes count. If nothing is eligible, say so instead of committing.
