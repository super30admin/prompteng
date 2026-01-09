# Week 11 — Day 5: Prompt Engineering Essentials

## Goal
Practice prompt engineering as an **engineering discipline**:
- design prompts for reliability, structure, and safety
- build an evaluation harness
- iterate based on measured failures

This lab is **offline** and uses a deterministic mock LLM so notebooks always run.

## Outcome
By the end you will be able to:
- Write prompts with clear roles, constraints, and formatting requirements
- Enforce **structured output** (JSON) and validate it
- Design test cases and score outputs with simple metrics
- Apply common patterns: few-shot, decomposition, self-check, refusal policies
- Diagnose failure modes: instruction conflicts, verbosity drift, injection, format breaks

## How to Start
Open:
- `prompteng_student_lab.ipynb`

Run top-to-bottom.

## Lab Rules
- Offline-only.
- Deterministic RNG.
- No hardcoded outputs.

## Out of Scope
- Calling real LLM APIs
- Tool calling / agents (Week 15)

## Dataset + Why
A small set of customer-support style requests with ground-truth labels.
We also include adversarial examples (prompt injection / format breaking) to test robustness.

---

## Sections / Tasks

### 0 — Baseline prompt
- Write a naive prompt and observe failures

### 1 — Structured output
- Require strict JSON schema
- Validate outputs, handle retries

### 2 — Evaluation harness
- Define a test set
- Compute accuracy + format validity rate

### 3 — Robustness
- Add defenses against prompt injection
- Add refusal rules

### 4 — Iteration
- Compare prompts A/B
- Analyze errors and improve

---

## Checkpoint Questions
1. Why is “format compliance” a first-class metric?
2. What are common causes of instruction drift?
3. How do you defend against prompt injection in retrieved context?
4. When is few-shot prompting harmful?

## Submission Expectations
- Completed notebook
- Reported metrics for at least 2 prompt versions
- Short error analysis + final prompt

## Stretch Problems
- Add a small reranker over candidate answers.
- Add multi-step chain-of-thought *without* leaking it in the final output.
- Add calibration: abstain when confidence is low.
