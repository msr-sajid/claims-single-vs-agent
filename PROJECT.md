---
project_id: 91dfa6f2-97b7-447d-82d0-f9d07de4ce71
status: building          # building | live | paused | archived
goal: "Compare one structured-output LLM call with a tool-using agent on a small claims task"
domain: ai-agents
audience: Me, and anyone choosing between a single call and an agent
---

# claims-single-vs-agent

> Single call vs agent on a fictional insurance-claims task, with tests and an answer key.

## Current state

_2026-11-26_ - Code, demo data, 8 tests and lint are done and published. A live run on the demo data is pending: the free OpenRouter daily limit (50) was used up, and it resets 2026-11-27 00:00 UTC. README reports the course-lab result (3/5 both, 22.8 s vs 35.4 s) and says so.

## Goals

- Rebuild the Week 1 Day 2 lab experiment as my own project, without course data.
- Run it live and add per-model results once the limit resets.

## Stack

Python 3.12, uv, OpenAI SDK pointed at OpenRouter, pydantic, pytest, ruff.

## Stack Deviation

`dak init` scaffolds React/FastAPI/Postgres. This is a command-line experiment with no UI, server or database, so the web scaffold was removed and the DAK identity, PROJECT.md and CONVENTIONS.md kept.

## Log

### Phase 1 - Build and publish (2026-11-26)

Wrote both approaches, an invented policy with five claims and an answer key, and tests with a fake client.

**Open questions**
- Which specific `:free` model scores best with the agent? Needs the daily limit to reset.

**Lessons**
- OpenRouter retries count against the daily free limit, so the client uses max_retries=1.
