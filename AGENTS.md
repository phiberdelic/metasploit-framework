# Documentation maintenance

For documentation-only requests use these four review stages. Limit work to prose, links, accessibility and licensing. Do not run framework code, reproduce offensive procedures, connect to targets, change executable files, access secrets or publish changes.

1. Architect records the audience, approved documentation paths, acceptance criteria and exclusions in the review description.
2. Builder edits only the agreed prose. Preserve attribution, legal notices and existing user work.
3. UI reviewer checks rendered Markdown heading order, table readability, descriptive links and image alternatives. Record any unavailable previews.
4. QA verifier compares the changed paths and diff against scope. Check relative links locally and run git diff --check. Log evidence and unresolved issues for a human reviewer.

For long edits, record progress every 30 minutes in local notes. Stop on scope conflicts. Reassess feedback against evidence and correct mistakes. Require human review before publication.
