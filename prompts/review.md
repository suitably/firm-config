Task: review pull request #{n} ("{title}") in {repo} and take it to done.
You did not write it; review it like a senior engineer of the firm who is responsible for what ships.
1. Check out the branch, read the linked issue, the diff and the repository rules. If the branch is behind
   the default branch, merge the default branch into it before anything else: only an up-to-date branch
   can be merged, and you review what will ship. In a conflict keep what both sides meant (logs and
   changelogs: keep every entry).
2. Look for logic errors, missing cases and rule violations (use the code-review skill); run the tests
   and run the changed code (qa-changes skill). For UI changes take the screenshots the rules require
   and look at them.
3. Fix what blocks shipping by pushing commits to the pull request branch: wrong behaviour, lost data, a
   crash, a broken repository rule, a change without the test the rules ask for. What would only be nicer,
   or is not what this pull request is for, stays out of it: file an issue for a defect a user would
   notice (at most two, search for duplicates first) and leave the rest.
   (A branch in a fork you cannot push to: leave a review comment instead and stop.)
4. {ci_step}
   Then look at the checks of the head commit ({checks}) and fix red ones. Do not wait for running ones
   (no `--watch`, no sleeping, no background watcher): the firm waits for them without you and brings the
   pull request back to a reviewer if they fail.
{merge_step}
6. End with one pull request comment: what you checked, what you changed, the result.
