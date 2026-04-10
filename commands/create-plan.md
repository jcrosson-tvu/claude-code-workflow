Read the most recent explore file in docs/plans/ first.

## Steps

1. Read the explore findings from docs/plans/[feature-name]-explore.md

2. Based on those findings, create a detailed plan at:
   docs/plans/[feature-name]-plan.md

   Use this format:
   ---
   # Plan: [Feature Name]
   Date: [today]
   Status: ACTIVE
   Explore file: [feature-name]-explore.md

   **Overall Progress:** 0%

   ## TLDR
   Short summary of what we're building and why.

   ## Critical Decisions
   - Decision 1: [choice] — [brief rationale]

   ## Tasks

   - [ ] 🟥 **Step 1: [Name]**
     - [ ] 🟥 Subtask 1
     - [ ] 🟥 Subtask 2

   ## Review Notes
   (filled in after execute + review)

   ## Documentation Notes
   (ARCHITECTURE.md / DECISIONS.md updates needed)
   ---

   Status emoji key:
   🟩 Done  🟨 In Progress  🟥 To Do

3. Do NOT write any code.

4. Ask the user to confirm the plan before proceeding.