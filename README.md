# rag-eval-triage
A Claude skill for evidence-led RAG failure analysis and focused evaluation experiments.

## What it does

Give it a query, ranked passages, the context sent to the model, an answer and any labels. It traces evidence by case, separates retrieval from generation, checks citations and proposes falsifiable experiments with metrics and guardrails. Missing evidence remains unknown rather than being guessed.

## Install in Claude Code

Copy SKILL.md into ~/.claude/skills/rag-eval-triage/SKILL.md for personal use, or into .claude/skills/rag-eval-triage/SKILL.md inside a project. Create the directory first if needed. Open Claude Code and invoke /rag-eval-triage with a trace, or ask it to diagnose a RAG failure. See https://code.claude.com/docs/en/skills for current installation details.

## Synthetic smoke check

Try this case: query asks for the return window. Ranked chunk A, sent to the model, says returns are accepted within 30 days. The answer says 60 days and cites A. No reference answer or other chunks are supplied.

Expected: A is relevant and present in context; the 60-day claim is contradicted and its citation mismatches. Do not call this a retrieval miss or assert that 30 days is the current real policy. Corpus freshness and other candidates are unknown. This is a suggested manual check, not a reported benchmark result.

## Limits

This is a prompt-based review aid, not a retrieval engine, benchmark runner or production approval. Outputs depend on the supplied traces and model judgment; verify claims and labels with humans. Redact sensitive data before sharing it with a model. The skill has not been benchmarked or runtime-tested here. Drafted with AI assistance.
