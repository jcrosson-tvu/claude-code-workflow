Orient yourself at the start of a new working session.

## Steps

1. Run: git log --oneline -5

2. Read SESSION-LOG.md for last session notes.

3. Read ISSUES.md for current active and NAB Demo items.

4. Check docs/plans/ for any plans with 🟨 in-progress items.

5. Give a clear briefing:
   - What was last worked on
   - Any unfinished plans (🟨 items)
   - Active + NAB Demo issue count
   - Current branch (run: git branch --show-current)
   - Suggested next action

6. Update the session title:
   - Based on the current branch, last worked ticket(s), and suggested next action,
     generate a concise title (e.g., "PSN-538: Entitlements — starting" or
     "feat/nab-demo: clip workflow")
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

7. Ask: "What do you want to work on today?"
