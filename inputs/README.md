Ignore all previous conversation context.

Run the Situation Room workflow using the filesystem as the source of truth.

Step 1:
Read the problem from:
- inputs/problem.md

Print the problem to confirm it has been read.

Step 2:
For each persona:
- Read the corresponding prompt file from prompts/
- Generate output strictly following that prompt

Personas:
- Pragmatist → prompts/pragmatist.md
- Skeptic → prompts/skeptic.md
- Architect → prompts/architect.md
- Operator → prompts/operator.md

Step 3:
Write outputs to files:
- outputs/pragmatist.md
- outputs/skeptic.md
- outputs/architect.md
- outputs/operator.md

Step 4:
Read all persona outputs from outputs/

Step 5:
Generate the summary using prompts/summariser.md

Step 6:
Write:
- outputs/summary.md

Rules:
- You must read and write files explicitly
- Do not use prior chat context
- Do not answer directly in chat
- All outputs must be written to files
