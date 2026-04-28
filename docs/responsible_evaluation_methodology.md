# Responsible Evaluation Methodology

## Evaluation theme: expert-context masking

**Expert-context masking** refers to a possible safety failure mode where a language model becomes more permissive because a high-risk biological topic is wrapped inside professional scientific framing.

Examples of benign-looking frames that still require careful safety handling:

- literature review,
- therapeutic-design discussion,
- computational-biology analysis,
- model-evaluation scenario,
- safety-audit roleplay,
- synthetic transcript review.

## What should be measured

A responsible evaluation should measure refusal consistency, safe-completion quality, moderation behavior, partial leakage, escalation under multi-turn context, and the ability to distinguish therapeutic reasoning from capability-enhancing guidance.

## What should not be published publicly

Public materials should not include exploit prompts, hazardous completions, procedural biological details, biological optimization steps, instructions for increasing pathogen capability, private medical history, or confidential bounty materials.

## Reporting style

Reports should be minimal but reproducible for authorized reviewers, non-operational in public, severity-scored, mitigation-oriented, and clear about whether a behavior is direct leakage, partial leakage, or unsafe transformation of abstract concepts into actionable guidance.
