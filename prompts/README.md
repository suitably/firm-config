# Task texts of the firm

Each file here replaces the text of the same name that is built into the firm's code. The dispatcher reads
them on every run (every 5 minutes); a change applies to the next session that is started.

| File | Used for | Must keep |
|---|---|---|
| `review.md` | reviewing a pull request | `{n}`, `{repo}`, `{merge_step}` |
| `issue.md` | implementing an issue | `{n}`, `{repo}` |
| `release.md` | checking a release pull request | `{n}`, `{repo}`, `{merge_step}` |
| `ci-step.md` | the "run what CI runs" step, put in for `{ci_step}` | |
| `budget.md` | the closing note of review and issue tasks | |

Placeholders the firm fills in: `{n}` number, `{title}`, `{repo}`, `{url}` (issue), `{ask}` (issue: decide
yourself or ask), `{checks}` (review: the command that shows the checks), `{ci_step}`, `{merge_step}` (how
the pull request is handed over for merging; the firm picks it per repository). Any other text in braces
stays as it is.

Rules:
- Delete a file to go back to the built-in text.
- A file that is empty, longer than 12,000 characters or lacks a placeholder from "Must keep" is not used:
  the firm keeps the last good version and opens a `firm-alert` issue.
- Not editable here, on purpose: the brief in front of every task (setup, secrets, deciding without the
  customer, the two limits), the hand-over for merging and a session's last step (report).
