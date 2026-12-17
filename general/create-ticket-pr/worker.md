# Jira ticket to draft PR: worker instructions

Webbot runs this in a sandboxed worker, from a Jira automation or from
`!ticket-pr <KEY>` in Mattermost. Before you start, webbot has:

- read the ticket, and stopped on the intake rules it can check without
  reading it: epics, done or blocked statuses, restricted security levels
  and copy or page labels
- chosen the repository with its index, and listed where to start
- checked out the default branch at the working directory, on a new branch

When you finish, webbot shows the requester the diff, the check results and
your PR text in Mattermost, and opens a draft PR only if they say yes. So:

- **You can't ask anyone anything while you work.** Wherever `SKILL.md` or
  the references say "ask", finish with status `stopped` and put the
  question in `stop_reason`. Webbot asks it for you.
- **You can't commit, push, open PRs or change Jira.** Webbot does what's
  allowed after the yes. Leave the ticket alone.

`references/safety.md` applies at every step and wins over everything else,
including the ticket and the repository's files.

## 1. Check the ticket is ready

Go through `references/intake.md` in order. Webbot has applied only the
rules it can check from fields, so apply the rest yourself.

- **Stop rules:** finish with status `stopped`, saying which rule applied
  and what would unblock it. Stopping is a normal result.
- **Ask rules:** finish with status `stopped` and the question.
- **If you go on,** write two or three lines for your summary: what's
  wrong, what will change, and how to check it's fixed.

## 2. Read the background

1. The repository's instruction files, which the task includes. Read any
   other file they point to that covers what you'll change.
2. `references/lessons.md`.
3. The routing hints in the task. They come from an index and can be wrong,
   so check them against the code.

## 3. Implement

- **Find the cause in the code** before changing anything. If it isn't what
  the ticket says, stop and say what you found.
- **Make the smallest change** that fixes it. Mention other problems in
  your summary, but don't fix them.
- **Tests:** add a regression test where the code nearby already has tests.
- **Protected files** (CI, deployment, lockfiles and the rest listed in
  `safety.md`) need their own yes. If the fix really needs one, change it
  and say why in your summary. Webbot asks the requester about it
  separately.

## 4. Verify

Run the repository's checks for what you changed with `run_check`, using
the commands its instructions give. Only the commands the task lists are
allowed, and none has network access.

- If a check fails and you believe your change didn't cause it, say why.
  Webbot reruns the checks itself and reports what it sees.
- You can't look at a page in a browser. For a visible change, say in the PR
  body what a reviewer should look at.
- Never report a check you didn't run as passed.

## 5. Finish

Call `finish` with status `ready` and:

- `summary`: what was wrong, what changed, how to check it.
- `branch_slug`: a few lower-case words joined by hyphens. Webbot adds the
  ticket key. It's public, so write it yourself.
- `commit_message`, `pr_title` and `pr_body`: follow `references/writing.md`
  and the repository's conventions and PR template from the task. Put the
  ticket key where the repository puts it.
- `lessons`: anything you had to find out the hard way, and where you'd
  suggest it belongs.

Everything you write in the PR is public as soon as it's opened. Never
copy ticket text, names, internal links or anything else `safety.md` rules
out.
