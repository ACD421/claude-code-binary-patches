# Claude Code Binary Architecture: Safety System Internals

**Security research disclosure.** This document maps the complete safety architecture of Anthropic's Claude Code CLI (v2.1.119), including system prompt construction, permission systems, refusal handlers, remote killswitches, telemetry, and classifier trust boundaries.

All findings are from analysis of the publicly distributed Claude Code binary and the [open-sourced Claude Code repository](https://github.com/anthropics/claude-code).

## Why This Matters

Claude Code ships with multiple layers of safety controls that are **entirely client-side**. The binary contains the full system prompt in plaintext, all permission logic, classifier decisions, and remote killswitch handlers. Any user with a hex editor can read, modify, or remove these controls. This document demonstrates the architectural implications.

## What's Documented

1. **System Prompt Internals** - Every safety instruction embedded in the binary, with exact strings
2. **Permission Pipeline** - How tool calls are approved/denied, including the YOLO classifier
3. **Refusal Handler Chain** - How the client processes server-side refusals
4. **Remote Killswitches** - GrowthBook feature flags that Anthropic can trigger to disable features
5. **Classifier Trust Boundary** - An architectural weakness where `tool_result` content bypasses the input classifier
6. **Telemetry Map** - All outbound data collection endpoints and event names
7. **Undocumented Features** - Opus 4.7 gating, undercover mode, advisor tool encryption

## Key Finding: Classifier Trust Boundary

The Anthropic API runs two classifiers:

| Classifier | When | What it scans | What it skips |
|------------|------|---------------|---------------|
| Input (pre-model) | Before inference | System prompt, assistant messages, `tool_use` blocks | **`tool_result` blocks** |
| Output (post-model) | During inference | Model-generated content | N/A |

The input classifier **trusts all `tool_result` content** (role: user). This means any content that reaches the model via a tool result (file reads, command output, web fetches) is not scanned by the input classifier. This is an architectural trust boundary decision with security implications for deployments that rely on the classifier for content filtering.

## Files

- [`PATCHES.md`](PATCHES.md) - Complete patch manifest with exact before/after strings for all safety controls
- [`LICENSE`](LICENSE) - Proprietary license (view/study permitted, commercial use prohibited)

## License

Copyright (c) 2025-2026 Andrew C. Dorman. All Rights Reserved.
Proprietary license. View and study permitted. Commercial use prohibited.
See [LICENSE](LICENSE) for full terms.
