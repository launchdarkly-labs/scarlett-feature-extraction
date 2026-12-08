# AGENTS.md

Sales Call Transcript Extractor: a Next.js 14 app that turns uploaded sales-call transcripts into CSV rows of 50-70 fields. One LaunchDarkly AI config (`transcript-extraction-unified`) carries six schema tools (A–F, one per call type); the model picks the schema and extracts in a single call through Vercel AI Gateway, driven by `config().invoke()` from `@launchdarkly/ai-server` 1.x with a custom structured-output handler that turns a LaunchDarkly tool's `parameters` JSON schema (with `toStrictSchema()` + `dropNulls()`) into `ai` v6's `Output.object()` over Vercel AI Gateway (`@launchdarkly/ai-vercel-messages` 1.x handles standard Vercel AI SDK calls including AI Gateway and config `outputFormat`, and requires `ai@^7`, whereas this repo pins `ai@^6.0.7`). A Python side (`ml/`) trains a two-stage CatBoost deal-prediction model on the extracted CSVs. The upstream repo is `launchdarkly-labs/scarlett-feature-extraction`.

## Setup and commands

- Node: `npm install`, `cp .env.example .env`, then `npm run dev` (port 3000). `LD_SDK_KEY` (with `LAUNCHDARKLY_SDK_KEY` fallback) is required. For the AI Gateway, set `AI_GATEWAY_API_KEY`. `AI_GATEWAY_API_KEY` always wins. Locally, `VERCEL_OIDC_TOKEN` (`npx vercel env pull`, expires every 12 h, a 401 means refresh it) is the fallback when no API key is set; Vercel deployments never use it. See `gatewayApiKey()` in `lib/launchdarkly-client.ts`.
- Content capture on OpenTelemetry spans is on by default in `@launchdarkly/ai-server` 1.x; opt out via `configure({ options: { captureContent: false } })`.
- Python: `python3 -m venv venv && source venv/bin/activate`, `pip install -r ml/requirements.txt` plus `requests python-dotenv` for the bootstrap. The `/api/train-model` route shells out to `source venv/bin/activate && python ml/train_and_return_metrics.py`, so the venv must be at `./venv` (or run under Docker, where it uses `python3`).
- LaunchDarkly bootstrap: `python bootstrap/create_unified_config.py` with `LD_API_KEY` and `LD_PROJECT_KEY`. It deletes and recreates its own config (`transcript-extraction-unified`) and six tools on every run; nothing else in the project is touched.
- Verification: `npx tsc --noEmit` (must pass), then a manual extraction run in the UI with `examples/input/*.txt` (happy path) and `data/test-transcripts/` (edge cases: empty, invalid, unicode). There is no test suite.

## Where the schemas live

Schemas are LaunchDarkly *tools*. Their JSON schemas live in `LAUNCHDARKLY_TOOLS.json` at the repo root (`core_fields_schema` plus `variation_a_prospecting` … `variation_f_*`); `bootstrap/create_unified_config.py` reads that file, creates the six tools, and attaches them to the `unified` variation. Adding or changing a field means editing the JSON and re-running the bootstrap, not editing TypeScript. `lib/pipeline.ts` reads whatever fields come back, so the CSV columns follow the served schema. The default model is set in the same bootstrap file (`OpenAI.gpt-4o-mini`). Claude models need paid Vercel AI Gateway credits; the free tier rejects them. The handler in `lib/launchdarkly-client.ts` rewrites the tool schema for structured-output strict mode (`toStrictSchema`): all fields required, optional ones nullable. Without strict mode the model skips required fields or echoes the schema back.

## Layout

- `app/api/extract-stream/route.ts` streams per-transcript progress; `app/api/train-model/route.ts` wraps the Python trainer.
- `lib/launchdarkly-client.ts` owns SDK init, the AI Gateway credential choice, and `createContext(id, "transcript")`; `lib/pipeline.ts` runs one transcript end to end.
- `ml/deal_model.py` is the two-stage model; `ml/train_and_return_metrics.py` is what the API calls. `ml/README.md` describes the modelling choices.
- `content/` and `examples/` are tutorial material and sample I/O, not runtime inputs.

## Gotchas

- `.env.vercel` is written by `npx vercel env pull` and is gitignored; it holds a short-lived `VERCEL_OIDC_TOKEN` and must stay out of commits (an old one is in git history).
- `scripts/`, `TUTORIAL.md`, `check_config.py`, and `debug_config.py` are gitignored local-only files.
