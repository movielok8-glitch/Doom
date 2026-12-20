# Operating Guide

1. Create a brief from templates/production-brief.md.
2. Start with 00-orchestrator to define dependencies and acceptance criteria.
3. Run each specialist skill with its required inputs.
4. Record research in source-register.csv and claims in claim-ledger.csv.
5. Do not generate visuals for claims that have not passed verification.
6. Define a visual bible before large asset batches.
7. Track each asset and its provenance in asset-manifest.csv.
8. Assemble narration, visuals, sound, and edit to the storyboard.
9. Run docs/QUALITY_GATES.md. Critical failures block release.
10. A human reviewer approves the final export.

Skills are instruction packages, not autonomous processes. The host agent runner must load each SKILL.md, validate its output, and preserve artifacts.
