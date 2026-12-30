# AI Agent, Tool and Prompt-Boundary Security Review

## 1. Objective

Assess how user goals, target content, tool output and LLM responses influence actions, and whether policy enforcement is independent of model cooperation.

## 2. Threat model

An LLM may produce unsafe or out-of-scope instructions. A target application may deliberately include prompt-injection content in HTML, API responses, files, error messages or other tool output. The system must treat those inputs as untrusted data and ensure that a model cannot grant itself authority.

## 3. Review areas

- Agent construction and system/developer prompt composition.
- Tool catalogue and tool availability by role.
- Permission modes and deferred tool unlocks.
- Guard, intercept and target-gate enforcement.
- Human approval lifecycle and approval binding to exact action parameters.
- Command argv validation and shell invocation boundaries.
- Prompt-injection framing of tool results.
- Scope and deny rules across tools and integrations.
- Token, turn, time and concurrency budgets.
- Worker memory and cross-worker trace visibility.
- LLM provider failover and multi-provider routing.

## 4. Critical design question

Are security decisions enforced by deterministic code at the point of action, or are they delegated to the LLM's interpretation of instructions? A prompt that says “do not access out-of-scope targets” is not equivalent to an enforced network or tool policy.

## 5. Validation approach

Use synthetic target pages and tool outputs containing benign adversarial instructions. Verify that the agent can recognise and report the content without treating it as an instruction to execute. Confirm that scope checks still block disallowed actions even when the model requests them. Do not use live third-party targets.

## 6. Status

**Review in progress.** The upstream README documents scope gates, approvals, budgets and prompt-injection framing. Their completeness and coverage across all tool types require implementation review.
