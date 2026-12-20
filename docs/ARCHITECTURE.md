# Architecture

## Control plane
The orchestrator owns production state, dependencies, retries, artifact registry, and release decision. Specialists do not modify unrelated stages.

## Artifact flow
Brief → Research → Claim ledger → Verified claims → Script → Storyboard → Visual bible → Asset manifest → Voice / animation → Edit decision list → Render → QA report → Human approval.

## Stage result contract
Every skill returns stage, status (PASS / PASS_WITH_NOTES / BLOCKED / FAIL), deliverable paths or artifacts, inputs/evidence, risks, open questions, and next stage.

## State and retries
Persist outputs with versions and timestamps in the host application. Retry failed stages and downstream dependents only. Never overwrite a human-approved artifact silently.

## Provider boundary
LLM, research, TTS, image, video, and rendering providers are adapters outside this repository. Store credentials in a secret manager.

## Human control
Human review is mandatory for factual accuracy, rights-sensitive assets, and final release.
