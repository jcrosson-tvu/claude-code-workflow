You are working on a project and thought of a bug,
feature, or improvement. Capture it properly.

<!-- ADAPT: This command is pre-wired for TVU's Jira setup (PSN board on tvunetworks.atlassian.net,
     parent epic PSN-535, Atlassian MCP tool). Adapt the Jira steps to your own project:
     - Replace PSN with your project key
     - Replace PSN-535 with your epic issue key (or remove the parent field)
     - Replace tvunetworks.atlassian.net with your Jira instance URL
     - Swap in whichever MCP or CLI tool your project uses for Jira integration
     - If you don't use Jira, replace steps 5–6 with your own issue tracker workflow -->

## Steps

1. If the user hasn't described the issue yet, ask them to describe it.

2. Ask ONE question: "What type is this?"
   - bug
   - story
   - task
   - idea (backlog)

3. Format the issue:
   - Clear title
   - Description (what and why, from an operator/PM perspective)
   - Type (maps to Jira issue type: Bug, Story, Task)
   - Priority: High / Normal / Low (default: Normal)
   - Effort estimate: Small / Medium / Large (default: Medium)
   - Phase:
     - Active (current sprint work)
     - NAB Demo (must-have for demo)
     - Phase 2 (post-launch improvements)
     - Idea (backlog / someday)

4. Append to ISSUES.md under the correct phase section.
   Create the section if it doesn't exist.

5. Create a Jira issue on the PSN board
   (tvunetworks.atlassian.net, project key: PSN):
   - Use issue type: Bug, Story, or Task
   - Set summary to the title
   - Set description to the formatted issue body
   - Add a label matching the phase: active, nab-demo, phase-2, idea
   - Set parent to PSN-535 (Command Bar epic) using the `parent` field in the
     createJiraIssue call — do NOT use an issue link, use the parent parameter directly
     so the ticket appears as a true child under the epic hierarchy

6. Update ROADMAP.md:
   - Read the current ROADMAP.md first
   - Identify which phase this issue belongs to
   - Check if the issue's capability or theme is already represented under that phase
   - If NOT already represented: add a bullet under the correct phase section describing
     the capability (not the ticket — the product goal it represents)
   - If already represented: skip (do not add duplicate themes)

7. Confirm ISSUES.md, ROADMAP.md, and Jira were all updated.
   Show the Jira issue key and URL.
