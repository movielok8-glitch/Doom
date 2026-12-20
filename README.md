# DOOM — Modular Video Fact-Check Production Skills

DOOM is a repository of specialist AI-agent skills for producing original, source-backed fact-check / explainer videos. Each skill owns one stage, accepts defined inputs, returns structured outputs, and passes work through the orchestrator.

## Pipeline
1. Brief & format
2. Research
3. Claim extraction
4. Fact verification
5. Scriptwriting
6. Storyboard
7. Visual bible
8. Asset generation
9. Voice performance
10. Animation / image-to-video
11. Editing
12. Sound design
13. Render engineering
14. Production QA

## Principles
- Separate verified facts, interpretation, and uncertainty.
- Maintain a source register and claim ledger; never invent citations.
- Use original scripts and visuals. References may inform format, not copy scenes, dialogue, or another creator's distinctive expression.
- Each stage returns deliverables, risks, open questions, and a status.
- Critical QA failures block release; a human approves the final export.

## How to use
Read AGENTS.md and docs/OPERATING_GUIDE.md. Specialist instructions are in skills/<stage>/SKILL.md. These are agent-like instruction packages; an AI runner must load and execute them. The repository alone does not run agents or render videos.

## Status
Skills framework initialized. Provider integrations, media generation, editing automation, and media tests remain separate implementation work.
