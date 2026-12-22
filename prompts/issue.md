Task: implement issue #{n} ("{title}") in {repo}: {url}
1. Read the issue and its comments. Milestones set no order: never stop because of a milestone.
   {ask} When it depends on an issue that is not done yet, do not ask:
   add a line `Depends on #<n>` (all of them) to the issue body if it is missing and stop; the firm
   takes the issue again by itself once those are closed. Remove `needs-owner` if only that blocked it.
2. Look for earlier work first: pull requests (open and closed) and pushed branches that name #{n}.
   Continue an unfinished one instead of starting over. If merged work already does what the issue asks,
   check it in the code, close the issue with a comment that says where, and stop.
3. Several independent parts, too much for one pull request a reviewer can check: do the part that helps
   a user most, completely, and file one issue for each part left (what and why, enough to do it without
   this one; start the body with "Split from #{n}."). Say so on this issue; the pull request still closes it.
4. Work on a new branch, follow the repository rules (tests, docs, screenshots for UI changes). A bug gets
   a test first that fails because of it.
5. {ci_step}
6. Open a pull request that says `Closes #{n}`, what changed, why and how you verified it.
   Do not wait for CI: never start a background watcher and never end your turn to wait for one.
7. Do not merge it yourself: a separate reviewer of the firm reviews and merges it.
