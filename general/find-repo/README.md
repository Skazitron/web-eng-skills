# find-repo

Say which repository and files a Jira ticket is about.

## Run it from webbot

- **Mattermost:** `!find-repo WD-12345`
- **Jira automation:** add a "Send web request" action:
  - URL: `https://<webbot>/webhooks/jira`
  - Method: POST, with the header `X-Webbot-Token` set to webbot's Jira token
  - Body: custom data, `{"skill": "find-repo", "issue": "{{issue.key}}", "requester": "{{initiator.accountId}}"}`. Webbot DMs the person who triggered the rule.

Webbot replies to the requester on Mattermost.

## Files

- `SKILL.md`: the instructions people use with their own agent.
- `skill.yaml`: how webbot runs it. Check it with `bun run check-skills <skills folder>` in webteam-webbot.
- No `answer.md`: the reply is the repository webbot picks.
