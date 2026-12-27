# OpenAnchor

LLM token-attribution middleware — capture, attribute, and observe every LLM call, with real OpenTelemetry export and real semantic caching.

<!-- badges:start -->
[![PyPI Version](https://img.shields.io/pypi/v/openanchor?logo=pypi&logoColor=white)](https://pypi.org/project/openanchor/)
[![PyPI Downloads](https://img.shields.io/pypi/dm/openanchor?label=downloads%2Fmonth&logo=pypi&logoColor=white)](https://pypistats.org/packages/openanchor)
[![Python Versions](https://img.shields.io/pypi/pyversions/openanchor?logo=python&logoColor=white)](https://pypi.org/project/openanchor/)
[![License](https://img.shields.io/github/license/Mullassery/OpenAnchor)](https://github.com/Mullassery/OpenAnchor/blob/main/LICENSE)

[![CI](https://github.com/Mullassery/OpenAnchor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mullassery/OpenAnchor/actions/workflows/ci.yml)

[![GitHub Stars](https://img.shields.io/github/stars/Mullassery/OpenAnchor?style=social)](https://github.com/Mullassery/OpenAnchor/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/Mullassery/OpenAnchor?style=social)](https://github.com/Mullassery/OpenAnchor/forks)
[![Last Commit](https://img.shields.io/github/last-commit/Mullassery/OpenAnchor)](https://github.com/Mullassery/OpenAnchor/commits/main)
[![Open Issues](https://img.shields.io/github/issues/Mullassery/OpenAnchor)](https://github.com/Mullassery/OpenAnchor/issues)
<!-- badges:end -->

## What it is

OpenAnchor is an in-process SDK that sits alongside your LLM calls — via a
LangChain middleware today, or by calling its collector API directly from any
provider — and captures token-consumption events. It breaks usage down across
six dimensions (phase, operation type, prompt template, session, model, and
pattern) and exposes that data through a query API.

It also ships real OpenTelemetry span export and a real semantic-caching layer,
both backed by actual embeddings and storage rather than mocked stand-ins.

## Features / Highlights

- **Token capture + 6D attribution** — phase, operation type, prompt template,
  session, model, and pattern, via `TokenCollector` / `AttributionModel` /
  `Analytics`.
- **Storage** — in-memory and SQLite event stores (indexed, WAL,
  connection-reused) with optional retention/TTL purging.
- **LangChain middleware** — `OpenAnchorMiddleware` wraps a runnable and captures
  usage transparently, reading real `usage_metadata`.
- **OpenTelemetry export** — every `capture_event` is wrapped in a real OTEL span;
  tracing is off by default and enabled via `configure_tracing(...)`.
- **Semantic caching** — embedding-based cache with real cosine-similarity
  search, SQLite storage, and hit-rate stats; 12 MCP tools
  (`cache_prompt_embedding`, `find_cached_similar`, `analyze_cache_hit_rate`, ...).
- **Cost governance** — `okf_*` token profiles, cost governance, and optimization
  tracking.
- **Privacy by default** — raw prompt/response capture is off by default (hash +
  length only), and opt-in captures are redacted for common PII/secrets.
- **Docker image** with a working entry point (`python -m openanchor`).

## Who it's for / Use cases

- **Attributing LLM cost/token spend** across sessions, models, and prompt
  templates in an existing app, without switching providers.
- **Wrapping a LangChain chain** to capture usage transparently via
  `OpenAnchorMiddleware`.
- **Reducing repeat-call cost** with real semantic caching.
- **Tracking optimization impact** over time with the cost-governance and
  token-profile modules.

## What it is not

- **Not a proxy or a hosted platform.** OpenAnchor is an in-process SDK with no
  network hop and no separate services to run — unlike proxy/async-logging
  platforms such as Helicone.
- **Not framework-agnostic yet.** The shipped integration is the LangChain
  middleware plus the direct collector API. The broader "drop-in across
  Cursor/Claude Code/Codex CLI/Deep Agents" pitch exists only in `planning/` as
  an earlier, aspirational design.
- **Not a content logger by default.** Raw prompt/response text is not captured
  unless you explicitly opt in.
- **Not production-certified.** The project is classified Alpha; audit the
  privacy and MCP-connector defaults before relying on it in regulated
  environments.

## Project status

**Alpha (v0.6.4).** The collector/attribution/analytics core, storage, LangChain
middleware, OTEL export, semantic caching, the MCP tools, and the cost-governance
modules are implemented and tested. See [CHANGELOG.md](CHANGELOG.md) for release
history and [docs/](docs/) for architecture and roadmap material.

## What is tested

**Well**: automated tests run the real code, including failures, against the real database or service it needs. **Partly**: only some paths are tested, or a local stand-in replaces the outside service. **No**: no automated test runs it. Try anything not marked **Well** with your own setup before you rely on it.

| Area | Tested | How | Not tested |
|---|---|---|---|
| Recording tokens, storage, six-way attribution | **Well** | Python tests with a real SQLite file | Many processes writing at once |
| Privacy: hashing, no raw prompts by default | **Well** | Python tests | No known gap |
| LangChain and OpenTelemetry | **Partly** | Python tests | A live collector; long-running applications |
| Semantic cache | **Partly** | A stand-in for the embedding model | A real embedding model |
| Provider pricing and instrumentation | **Partly** | Stand-ins | Real provider replies |
| `federated_learning`, `model_evolution`, `multi_agent_optimization` | **Partly** | Unit tests of each part | Not connected: call it yourself |

Last checked: 2026-12-23.

## Auto-instrumentation

Bridge OpenLLMetry/OpenInference instrumentors into OpenAnchor without changing
your application code:

```bash
pip install "openanchor[auto-instrument]"
```

```python
from openanchor import TokenCollector, enable_auto_instrumentation

collector = TokenCollector()
enable_auto_instrumentation(collector)  # enables every installed instrumentor

# Any OpenAI/Anthropic/LangChain call now produces a TokenEvent automatically.
print(collector.get_all_events())
```

The adapter maps `gen_ai.usage.*` / `llm.token_count.*` attributes, model,
provider, session and latency into OpenAnchor's existing event model. It skips
OpenAnchor's own spans to prevent recursion and deduplicates by trace/span id.
If no instrumentor is installed it raises `InstrumentationUnavailable` rather
than silently doing nothing.

## Installation

```bash
pip install openanchor
# with OTLP exporter support:
pip install "openanchor[otel]"
```

Development install:

```bash
pip install -e ".[dev]"
```

## Quick start

```python
from openanchor import TokenCollector, Analytics, AttributionModel

collector = TokenCollector()
collector.set_session("session_1")

collector.capture_event(
    call_id="call_1",
    model="gpt-4",
    provider="openai",
    input_tokens=120,
    output_tokens=45,
)

attribution = AttributionModel(collector.store)
analytics = Analytics(collector, attribution)

summary = analytics.get_summary("session_1")
print(summary["total_tokens"], summary["by_operation"])
```

Or wrap a LangChain runnable directly:

```python
from openanchor.middleware.langchain import OpenAnchorMiddleware

middleware = OpenAnchorMiddleware(project_name="my_app")
wrapped_chain = middleware(my_langchain_runnable)

result = wrapped_chain.invoke({"model": "gpt-4", "prompt": "..."})
print(middleware.get_session_stats())
```

Runnable examples live in `examples/basic_usage.py` and
`examples/mcp_openanchor.py`.

## Usage

Enable OpenTelemetry tracing:

```python
from openanchor import configure_tracing

configure_tracing(exporter="console")  # safe default, no network calls
# or: configure_tracing(exporter="otlp", otlp_endpoint="http://localhost:4318/v1/traces")
```

Semantic caching:

```python
from openanchor import SemanticCache
from openanchor._mcp_tools import OpenAnchorMCPHandler

cache = SemanticCache(cache_db_path="cache.db")
handler = OpenAnchorMCPHandler(cache)

await handler.cache_prompt_embedding("Summarize this report", response="...")
matches = await handler.find_cached_similar("Summarize this report for me")
```

Privacy controls:

```python
from openanchor import SqliteEventStore
from openanchor.middleware.langchain import OpenAnchorMiddleware

store = SqliteEventStore("events.db", retention_days=30)
middleware = OpenAnchorMiddleware(
    store=store,
    capture_raw_content=False,       # default; only hash+length stored
    # capture_raw_content=True,      # opt in to store excerpts
    # redact_captured_content=True,  # default when opted in
)
```

Docker:

```bash
docker build -t openanchor .
docker run -p 8080:8080 openanchor
curl http://localhost:8080/health
```

## Documentation

- [QUICKSTART.md](QUICKSTART.md) — the fastest path to a working capture.
- [OTEL_SETUP_GUIDE.md](OTEL_SETUP_GUIDE.md) — tracing config, env-var-only
  setup, and the span attribute reference.
- [docs/MCP_TOOLS.md](docs/MCP_TOOLS.md) — reference for all 12 MCP tools
- [docs/INTEGRATION_GUIDE.md](docs/INTEGRATION_GUIDE.md) — integration and deployment flow
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) — common failures and diagnosis
- [PRODUCTION_DEPLOYMENT.md](PRODUCTION_DEPLOYMENT.md) — deployment and MCP
  connector security defaults.
- [CHANGELOG.md](CHANGELOG.md) — release history.
- [examples/](examples/) — runnable examples.

## Known issues and deferred work

**Blocked / failed:**
- More framework adapters. (OpenLLMetry/OpenInference auto-instrumentation has shipped; see [Auto-instrumentation](#auto-instrumentation).)

**Rejected / deferred:**
- A dashboard; export to Langfuse/Phoenix/Helicone.

Full shipped/blocked/rejected detail: [`docs/internal/QUEUE_STATUS.md`](docs/internal/QUEUE_STATUS.md).

## Contributing

Contributions are welcome. Run the same checks CI runs:

```bash
pip install -e ".[dev]"
pytest tests/ -v
ruff check .
mypy openanchor/
bandit --ini .bandit -r openanchor/
```

## Part of LLM Tooling & Intelligence

OpenAnchor is one of ten tools in the [LLM Tooling & Intelligence](https://github.com/Mullassery#llm-tooling--intelligence) family. Each tool runs on its own and owns one job. Shared contracts between them are being added; this section says plainly which connections exist today and which are planned.

| Layer | Repo | Owns |
|---|---|---|
| Core infrastructure | [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc) | Token counts, the price list, usage reconciliation |
|  | [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager) | Routing model calls across hosted and local providers |
|  | **OpenAnchor** (this repo) | Attributing token usage and cost inside your app |
|  | [PyStreamAI](https://github.com/Mullassery/PyStreamAI) | Serving and deploying your own models |
| Context engineering | [PyContextFold](https://github.com/Mullassery/PyContextFold) | Folding content to fit a token budget, with loss labels |
|  | [PyStreamMCP](https://github.com/Mullassery/PyStreamMCP) | Query planning and source discovery for agents |
|  | [PyStreamPDF](https://github.com/Mullassery/PyStreamPDF) | Turning PDFs into token-budgeted chunks |
| RAG intelligence | [PyVectorHound](https://github.com/Mullassery/PyVectorHound) | Why retrieval is weak |
| Agent observability | [PyAgentHound](https://github.com/Mullassery/PyAgentHound) | Why an agent run failed |
| Applied AI | [PyInterviewBot](https://github.com/Mullassery/PyInterviewBot) | Voice AI interviews on local models |

### What this repo owns

**Owns**

- Capturing calls an app makes directly, for example through LangChain middleware
- Attributing usage and cost across dimensions (tenant, feature, session and more)
- Spend reports, alerts and recommendations

**Does not own** (and who does)

- Prices and token counts: [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc)
- PII detection and redaction: [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore)
- Choosing a model or blocking a call: [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager)
- Response caching: [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager)
- Per-run debugging traces: [PyAgentHound](https://github.com/Mullassery/PyAgentHound)

**Overlaps still in the code** (to be handed to the owner)

- `semantic_cache.py`: response caching belongs to [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager)
- `privacy.py` regex redaction: PII detection and redaction belong to [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore)
- `model_evolution.ModelSelector`: model choice belongs to [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager); OpenAnchor should recommend, not select

Where this repo's code still overlaps another tool's job, the owner's version is the reference and this repo will delegate to it.

### Works with today

- Vendors [PyTokenCalc](https://github.com/Mullassery/PyTokenCalc) in `vendors/pytokencalc`, but the collector does not yet compute cost with it.
- Exports spans with `gen_ai.*` and `llm.*` attributes, which [PyAgentHound](https://github.com/Mullassery/PyAgentHound)'s OTLP ingest reads. This hand-off has not been tested end to end.
- [PyContextFold](https://github.com/Mullassery/PyContextFold) has an optional benchmark adapter.

### Planned family integrations

- Compute cost with the vendored PyTokenCalc when the caller passes none.
- Consume `llm-usage.v1` records from [PyInferenceManager](https://github.com/Mullassery/PyInferenceManager) and [PyStreamAI](https://github.com/Mullassery/PyStreamAI) instead of re-deriving usage.
- PII detection and redaction move to [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore), which owns them for the family. `openanchor.privacy` is the starting point and will then call PyPrivacyCore.

### Privacy, PII and consent

- Raw prompt and response capture is off by default. When enabled, a regex redaction pass runs by default, and a content hash and length are always recorded.
- Regex redaction is a safety net, not a compliance guarantee.
- Planned: tag stored events with a pseudonymous `subject_ref` and add a [PyDSR](https://github.com/Mullassery/PyDSR) connector so one person's events can be exported or erased.
- The family's privacy plumbing is planned to use [PyConsent](https://github.com/Mullassery/PyConsent) (consent decisions), [PyPrivacyCore](https://github.com/Mullassery/PyPrivacyCore) (PII detection and redaction, records of processing, retention, DPIA screening) and [PyDSR](https://github.com/Mullassery/PyDSR) (access and erasure requests), shared with the MarTech tools.

### Other related projects

- [PyAPICheck](https://github.com/Mullassery/PyAPICheck) — API security discovery, including MCP and agent security graphs

[Browse all projects →](https://github.com/Mullassery)

## License

This project is licensed under the [Apache License 2.0](LICENSE).
