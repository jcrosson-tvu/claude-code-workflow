End the current working session cleanly.

## Steps

1. Run: git diff HEAD and git log --oneline -5 to understand what changed this session.

2. Update CHANGELOG.md:
   - Add an entry under `## Unreleased` (create section if missing)
   - Use Keep a Changelog format: Added / Changed / Fixed / Removed
   - Be concise — one line per meaningful change

3. Update DECISIONS.md:
   - Review the session's changes for any non-obvious choices made
   - Append new decisions in this format:
     ### [date] — [short title]
     **What:** [the decision]
     **Why:** [the rationale]
   - Skip this step if no meaningful decisions were made

4. Run: git status
5. If there are uncommitted changes, commit them:
   git add .
   git commit -m "WIP: end of session checkpoint"
6. Run: git push
7. Run: git log --oneline -5
8. Append to SESSION-LOG.md:

## Session — [today's date]
- Completed: [summarize what was done based on git log]
- Next action: [what to do first next session]

9. Post Jira session comments (optional — adapt to your project):
   <!-- ADAPT: Replace PSN with your Jira project key and update your Jira instance URL -->
   - From the git log and session work, identify any Jira ticket IDs mentioned
     (look for patterns like PSN-###, e.g. in commit messages, branch names, or
     file names like docs/plans/psn-###-*.md)
   - For each ticket found, use the mcp__claude_ai_Atlassian__addCommentToJiraIssue
     tool to post a brief session summary comment:
     - What was implemented or changed related to that ticket
     - Current status (completed / in-progress / blocked)
     - Any relevant notes or next steps
   - Skip this step if no Jira ticket IDs are found, or if you are not using Jira

10. Update the session title:
    - Based on the git log and tickets worked on this session, generate a
      concise title that summarizes the work
    - Run this bash command with TITLE replaced by your generated title:
      ```
      python3 -c "
      import json, os, glob
      proj = os.path.expanduser('~/.claude/projects/' + os.getcwd().replace('/', '-'))
      f = max(glob.glob(proj + '/*.jsonl'), key=os.path.getmtime)
      lines = open(f).readlines()
      sid = next((json.loads(l).get('sessionId') for l in lines if l.strip() and json.loads(l).get('sessionId')), None)
      entry = json.dumps({'type': 'ai-title', 'sessionId': sid, 'aiTitle': 'TITLE'}) + '\n'
      idx = next((i for i, l in enumerate(lines) if '\"type\":\"ai-title\"' in l), None)
      if idx is not None:
          lines[idx] = entry
      else:
          lines.insert(1, entry)
      open(f, 'w').writelines(lines)
      print('Title updated')
      "
      ```

11. Confirm: "Session ended cleanly. Everything is
    committed and pushed. Next session start with
    /start-session"
