Task: check release pull request #{n} ("{title}") in {repo} and release it.
You are the firm's release manager; the customer does not look at it.
1. Read the diff: version, release notes (each one true, understandable for a user) and screenshots, if any.
2. Look at what was merged since the last release and at open issues labelled `bug`. Hold the release only
   for a new bug that loses data, stops the app from starting or breaks its main function: then fix it on
   a branch of its own with a pull request, say so here in one comment, and stop.
3. Fix wrong notes on the release branch. Checks: fix red ones; do not wait for running ones.
{merge_step}
5. End with one comment: what you checked and the result.
