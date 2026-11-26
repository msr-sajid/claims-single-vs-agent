# CONVENTIONS - claims-single-vs-agent

- Pure Python 3.12+ project managed with `uv`. Source in `src/claims_compare/`, tests in `tests/`, demo data in `data/`.
- One responsibility per module; keep modules under 200 lines and functions under 50.
- Both approaches return the same dict shape (`claim_id`, `decision`, `payout`, `calls`, `seconds`) so scoring is shared.
- Env vars are `SCREAMING_SNAKE_CASE` (`OPENROUTER_API_KEY`, `CLAIMS_MODEL`). Never commit `.env`.
- Tests use a fake client: no network, no key.
- Demo data is invented. Do not add course or customer data to this repo.
- Finish line: `uv run pytest` and `uv run ruff check .` both clean.
