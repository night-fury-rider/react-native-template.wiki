# Code Style & File Organization
* Sort all methods in a file alphabetically by name. This applies to every file, regardless of type.
* Do not export methods individually. Instead, keep a single export of all methods at the end of the file.
* Do not mix inline export keywords with a trailing export block
* Always wrap conditional blocks in curly brackets {}, even for single-line if, else, for, while, etc.
* Do not use console.log or console.error anywhere in the codebase.
* Use LoggerService instead for all logging.
* Do not hardcode strings that are shown to the user directly in the code.
* Keep all user-facing strings in strings.constants.js and reference them from there.


# Git Commit Messages
* Write commit messages in past tense, describing what was done in this commit.
* Use natural, human-readable language — the message should read like a plain description of the change, not a tagged or templated entry.
* Do not use conventional-commit prefixes or robotic tags such as feat:, fix:, chore:, docs:, refactor:, style:, test:, build:, ci:, perf:, or revert:.
* Keep the message to 1 line, or 2 lines maximum if extra context is truly needed.
* Start with a capital letter. Do not end with a period.
* Be specific and meaningful — describe the actual change, not vague phrases like "Updated code" or "Fixed stuff."
