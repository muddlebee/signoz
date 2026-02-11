# LLM Observability Enhancement Plan for SigNoz

## Table of Contents

- [1. Current Architecture](#1-current-architecture)
- [2. How LLM Observability Works Today](#2-how-llm-observability-works-today)
- [3. Data Capture Analysis](#3-data-capture-analysis)
- [4. Logfire-Inspired Capabilities](#4-logfire-inspired-capabilities)
- [5. Implementation Plan](#5-implementation-plan)
- [6. Integration Points in Codebase](#6-integration-points-in-codebase)
- [7. Summary Matrix](#7-summary-matrix)

---

## 1. Current Architecture

SigNoz is built on OpenTelemetry (OTEL) standards with a three-layer architecture:

```
┌──────────────────┐     OTLP/gRPC (4317)     ┌─────────────────────┐     ClickHouse     ┌──────────────┐
│  Data Producers   │  ──────────────────────>  │  SigNoz OTEL        │  ───────────────>  │  ClickHouse  │
│  (Codex, Logfire, │  OTLP/HTTP  (4318)       │  Collector          │  traces/logs/      │  Database    │
│   Traceloop, etc) │                          │                     │  metrics           │              │
└──────────────────┘                           └─────────────────────┘                    └──────────────┘
                                                       │                                        │
                                                       │ signozspanmetrics/delta                │
                                                       ▼                                        │
                                               ┌─────────────────────┐                         │
                                               │  Derived APM Metrics│                         │
                                               └─────────────────────┘                         │
                                                                                               │
                                                                                               ▼
                                               ┌─────────────────────┐              ┌──────────────────┐
                                               │  SigNoz Frontend    │  <─────────  │  Query Service   │
                                               │  (React)            │    REST API  │  (Go)            │
                                               └─────────────────────┘              └──────────────────┘
```

### Key Components

- **OTEL Collector**: Receives OTLP data via gRPC/HTTP, processes it (batching, span metrics), exports to ClickHouse
  - Config: `.devenv/docker/signoz-otel-collector/otel-collector-config.yaml`
  - Production config: `deploy/docker/otel-collector-config.yaml`
- **ClickHouse**: Stores traces in `signoz_traces`, logs in `signoz_logs`, metrics in `signoz_metrics`/`signoz_meter`
- **Query Service**: Go backend that queries ClickHouse (`pkg/query-service/`)
- **Frontend**: React app (`frontend/src/`)

### Trace Storage Schema

Traces are stored with typed attribute maps (from `pkg/telemetrytraces/field_mapper.go`):

| Column | Type | Purpose |
|--------|------|---------|
| `timestamp` | DateTime64(9) | Span start time |
| `trace_id` | FixedString(32) | Trace identifier |
| `span_id` | String | Span identifier |
| `parent_span_id` | String | Parent span for tree structure |
| `name` | LowCardinality(String) | Span name (e.g., `openai.chat.completions`) |
| `duration_nano` | UInt64 | Span duration in nanoseconds |
| `status_code` | Int16 | Span status |
| `has_error` | Bool | Error flag |
| `attributes_string` | Map(LowCardinality(String), String) | String attributes |
| `attributes_number` | Map(LowCardinality(String), Float64) | Numeric attributes |
| `attributes_bool` | Map(LowCardinality(String), Bool) | Boolean attributes |
| `resources_string` | Map(LowCardinality(String), String) | Resource attributes |
| `resource` | JSON | Resource as JSON |
| `events` | Array(String) | Span events |

### Materialized Columns (Performance Optimization Pattern)

SigNoz materializes frequently-queried attributes into dedicated columns for faster lookups:

```
attribute_string_http$$route
attribute_string_db$$system
attribute_string_rpc$$system
attribute_string_rpc$$service
attribute_string_messaging$$system
resource_string_service$$name
```

This pattern is relevant for Phase 2 GenAI attribute materialization.

### Log Storage Schema

Logs follow a similar structure (from `pkg/telemetrylogs/field_mapper.go`):

| Column | Type | Purpose |
|--------|------|---------|
| `body` | String | Log body text |
| `body_json` | JSON | Structured JSON body |
| `attributes_string` | Map(LowCardinality(String), String) | String attributes |
| `attributes_number` | Map(LowCardinality(String), Float64) | Numeric attributes |
| `trace_id` | String | Correlation to traces |
| `span_id` | String | Correlation to spans |

---

## 2. How LLM Observability Works Today

### Existing Integrations

SigNoz already supports 28+ LLM integrations listed at https://signoz.io/docs/llm-observability/:

| Integration | Type | How It Sends Data |
|------------|------|-------------------|
| **OpenAI Codex CLI** | Built-in OTLP exporter | `[otel]` section in `~/.codex/config.toml` points to SigNoz endpoint |
| **Traceloop (OpenLLMetry)** | Python SDK | `TRACELOOP_BASE_URL` env var points to SigNoz |
| **OpenLIT** | Python SDK | `OTEL_EXPORTER_OTLP_ENDPOINT` env var points to SigNoz |
| **Pydantic Logfire** | Python SDK | `logfire.configure(send_to_logfire=False)` + OTEL env vars |
| **LangChain** | Built-in OTEL callbacks | Standard OTEL env vars |
| **LlamaIndex** | OTEL package | Standard OTEL env vars |

All integrations follow the same pattern:
1. **Client-side SDK** instruments LLM calls and produces OTEL spans/logs/metrics
2. **OTLP protocol** transports data to SigNoz's collector (gRPC port 4317 or HTTP port 4318)
3. **SigNoz collector** receives it like any other OTEL data -- no special handling
4. **ClickHouse** stores GenAI attributes in the generic `attributes_string`/`attributes_number` maps

### Onboarding Configuration

LLM integrations are configured in:
`frontend/src/container/OnboardingV2Container/onboarding-configs/onboarding-config-with-links.json`

Each entry follows the pattern:
```json
{
    "dataSource": "openlit",
    "label": "OpenLIT",
    "imgUrl": "/Logos/openlit.svg",
    "tags": ["LLM Monitoring"],
    "module": "apm",
    "relatedSearchKeywords": ["llm", "llm monitoring", "openlit", ...],
    "link": "/docs/openlit/"
}
```

### GenAI Semantic Conventions

The OpenTelemetry GenAI semantic conventions (currently in "Development" status) define standardized attributes:

| Attribute | Type | Example |
|-----------|------|---------|
| `gen_ai.request.model` | string | `gpt-4-turbo` |
| `gen_ai.response.model` | string | `gpt-4-turbo-2024-04-09` |
| `gen_ai.operation.name` | string | `chat`, `embeddings` |
| `gen_ai.provider.name` | string | `openai`, `anthropic` |
| `gen_ai.usage.input_tokens` | number | `245` |
| `gen_ai.usage.output_tokens` | number | `156` |
| `gen_ai.prompt.0.content` | string | User prompt text |
| `gen_ai.prompt.0.role` | string | `user`, `system` |
| `gen_ai.completion.0.content` | string | Model response text |
| `gen_ai.conversation.id` | string | Session identifier |
| `gen_ai.agent.id` | string | Agent identifier |
| `gen_ai.agent.name` | string | Agent name |

The codebase already handles these -- test data in `pkg/telemetrylogs/test_data.go` includes `gen_ai.completion.0.content`.

---

## 3. Data Capture Analysis

### Already Captured (Available in ClickHouse Today)

| Data Point | Where Stored | Queryable? |
|-----------|-------------|------------|
| Model name | `attributes_string['gen_ai.request.model']` | Yes |
| Provider | `attributes_string['gen_ai.provider.name']` | Yes |
| Operation type | `attributes_string['gen_ai.operation.name']` | Yes |
| Input tokens | `attributes_number['gen_ai.usage.input_tokens']` | Yes |
| Output tokens | `attributes_number['gen_ai.usage.output_tokens']` | Yes |
| Prompt content | `attributes_string['gen_ai.prompt.N.content']` | Yes |
| Response content | `attributes_string['gen_ai.completion.N.content']` | Yes |
| Prompt role | `attributes_string['gen_ai.prompt.N.role']` | Yes |
| Conversation ID | `attributes_string['gen_ai.conversation.id']` | Yes |
| Agent ID/name | `attributes_string['gen_ai.agent.*']` | Yes |
| Span latency | `duration_nano` (intrinsic column) | Yes |
| Error status | `has_error`, `status_code` (intrinsic columns) | Yes |
| Trace structure | `trace_id`, `span_id`, `parent_span_id` | Yes |
| Service name | `resource_string_service$$name` (materialized) | Yes |
| Span events | `events` array | Yes |
| OTEL metrics | `signoz_metrics` / `signoz_meter` databases | Yes |
| Log records | `signoz_logs` database with body + attributes | Yes |

### Not Captured (Needs New Work)

| Data Point | Why Missing | Where to Add |
|-----------|------------|--------------|
| Aggregated tokens per trace tree | Per-span only, no parent rollup | Query-time computation in Go backend |
| Cost estimation | Not a telemetry attribute, needs pricing lookup | Frontend constant or backend API |
| Evaluation scores | Separate signal, not in OTEL standard | New ClickHouse table + API |
| Telemetry validation | OTEL accepts all data as-is | New collector processor |

---

## 4. Logfire-Inspired Capabilities

Pydantic Logfire offers several capabilities that could enhance SigNoz's LLM observability:

### 4.1 Structured Logging with Pydantic Validation

**What Logfire Does:** Validates logged data against Pydantic schemas at runtime, ensures type safety.

**SigNoz Potential:** Add a validation processor in the OTEL Collector that validates incoming span attributes against JSON schemas. Flags or rejects invalid data.

### 4.2 SQL Query Interface

**What Logfire Does:** Provides SQL queries directly on traces/logs.

**SigNoz Already Has:** ClickHouse backend (same technology). Could expose SQL editor in frontend for power users.

**Example LLM Queries:**
```sql
-- Token usage by model
SELECT
  attributes_string['gen_ai.request.model'] as model,
  SUM(attributes_number['gen_ai.usage.input_tokens']) as input_tokens,
  SUM(attributes_number['gen_ai.usage.output_tokens']) as output_tokens
FROM distributed_signoz_index_v2
WHERE timestamp >= now() - INTERVAL 1 DAY
GROUP BY model;

-- Cost estimation
SELECT
  date_trunc('hour', timestamp) as hour,
  attributes_string['gen_ai.request.model'] as model,
  SUM(attributes_number['gen_ai.usage.input_tokens']) * 0.00003 +
  SUM(attributes_number['gen_ai.usage.output_tokens']) * 0.00006 as estimated_cost
FROM distributed_signoz_index_v2
WHERE attributes_string['gen_ai.provider.name'] = 'openai'
GROUP BY hour, model;
```

### 4.3 Metrics Aggregation Within Spans

**What Logfire Does:** Aggregates metrics (like token counts) across nested spans, shows totals at parent span level.

**SigNoz Enhancement:** Compute aggregations at query time in the trace detail API -- walk the span tree bottom-up and sum `gen_ai.usage.*` attributes onto parent spans.

### 4.4 Prompt and Response Viewer

**What Logfire Does:** Beautiful rendering of LLM prompts and completions with formatting.

**SigNoz Enhancement:** Detect spans with `gen_ai.*` attributes and render a specialized LLM summary panel instead of raw key-value pairs.

### 4.5 Automatic Cost Tracking

**What Logfire Does:** Calculates costs based on token usage and model pricing.

**SigNoz Enhancement:** Frontend pricing lookup table + cost calculation from existing token/model attributes.

### 4.6 Evaluation Metrics

**What Logfire Does:** Tracks evaluation scores alongside traces, correlates evals with production behavior.

**SigNoz Enhancement (Future):** New ClickHouse table + API + UI for evaluation data linked by trace_id.

---

## 5. Implementation Plan

### Phase 1: LLM-Aware UI (Frontend Only)

**Effort:** ~2-4 weeks | **Backend changes:** None | **Collector changes:** None

#### 1a. LLM Span Detection Utility

Create a utility to identify LLM spans from their attributes.

**File:** `frontend/src/container/SpanDetailsDrawer/utils.ts` (extend existing)

```typescript
const LLM_ATTRIBUTE_PREFIXES = ['gen_ai.', 'llm.'];

export function isLLMSpan(span: Span): boolean {
  if (!span.tagMap) return false;
  return Object.keys(span.tagMap).some(key =>
    LLM_ATTRIBUTE_PREFIXES.some(prefix => key.startsWith(prefix))
  );
}

export function extractLLMMetadata(tagMap: Record<string, string>) {
  return {
    model: tagMap['gen_ai.request.model'] || tagMap['gen_ai.response.model'],
    provider: tagMap['gen_ai.provider.name'],
    operation: tagMap['gen_ai.operation.name'],
    inputTokens: Number(tagMap['gen_ai.usage.input_tokens']) || 0,
    outputTokens: Number(tagMap['gen_ai.usage.output_tokens']) || 0,
    prompts: extractNumberedAttributes(tagMap, 'gen_ai.prompt'),
    completions: extractNumberedAttributes(tagMap, 'gen_ai.completion'),
  };
}

function extractNumberedAttributes(tagMap: Record<string, string>, prefix: string) {
  const messages: Array<{ role?: string; content?: string }> = [];
  let i = 0;
  while (tagMap[`${prefix}.${i}.content`] !== undefined) {
    messages.push({
      role: tagMap[`${prefix}.${i}.role`],
      content: tagMap[`${prefix}.${i}.content`],
    });
    i++;
  }
  return messages;
}
```

#### 1b. LLM Span Summary Component

New component that renders when an LLM span is selected in the trace waterfall.

**New file:** `frontend/src/container/SpanDetailsDrawer/LLMSpanSummary/LLMSpanSummary.tsx`

**Hook into:** `frontend/src/container/SpanDetailsDrawer/SpanDetailsDrawer.tsx` (line ~970, before `<section className="attributes-events">`)

```tsx
{selectedSpan && isLLMSpan(selectedSpan) && (
  <LLMSpanSummary span={selectedSpan} />
)}
```

**Component layout:**
```
┌────────────────────────────────────────────┐
│ 🤖 LLM Call                               │
│ Model: gpt-4-turbo    Provider: openai     │
│ Tokens: 245 in → 156 out  (401 total)     │
│ Est. Cost: $0.0045                         │
│                                            │
│ ┌─ Prompt ───────────────────────────────┐ │
│ │ [system] You are a helpful assistant   │ │
│ │ [user] What is SigNoz?                 │ │
│ └────────────────────────────────────────┘ │
│ ┌─ Response ─────────────────────────────┐ │
│ │ SigNoz is an open-source observability │ │
│ │ platform built on OpenTelemetry...     │ │
│ └────────────────────────────────────────┘ │
└────────────────────────────────────────────┘
```

#### 1c. Cost Calculator

Static pricing lookup -- no backend needed.

**New file:** `frontend/src/constants/llmPricing.ts`

```typescript
export const LLM_PRICING: Record<string, { input: number; output: number }> = {
  'gpt-4': { input: 0.03, output: 0.06 },
  'gpt-4-turbo': { input: 0.01, output: 0.03 },
  'gpt-4o': { input: 0.005, output: 0.015 },
  'gpt-4o-mini': { input: 0.00015, output: 0.0006 },
  'gpt-3.5-turbo': { input: 0.0015, output: 0.002 },
  'claude-3-opus': { input: 0.015, output: 0.075 },
  'claude-3-sonnet': { input: 0.003, output: 0.015 },
  'claude-3-haiku': { input: 0.00025, output: 0.00125 },
  // ... extensible
};

export function estimateCost(model: string, inputTokens: number, outputTokens: number): number {
  const pricing = LLM_PRICING[model] || LLM_PRICING[model.split('-').slice(0, -1).join('-')];
  if (!pricing) return 0;
  return (inputTokens / 1000) * pricing.input + (outputTokens / 1000) * pricing.output;
}
```

#### 1d. Pre-built Dashboard Templates

Dashboard JSON templates using existing query builder against `gen_ai.*` attributes.

**Panels to include:**
- Token Usage Over Time (time series, grouped by model)
- Latency by Model (bar chart)
- Error Rate by Provider (time series)
- Cost Over Time (time series, token count * pricing)
- Top Models by Request Count (pie chart)
- Request Volume Over Time (time series)

**Reference:** Similar to the Codex dashboard template already referenced at https://signoz.io/docs/codex-monitoring/

---

### Phase 2: Enhanced Query & Aggregation

**Effort:** ~4-8 weeks | **Backend changes:** Yes (Go) | **Collector changes:** Possibly (materialization)

#### 2a. LLM-Specific Filters in Trace Explorer

**Where:** `frontend/src/container/TracesExplorer/` and `frontend/src/container/QueryBuilder/`

Add preset filter groups for LLM traces:
- Quick filter: "Show only LLM spans" → `WHERE attribute.gen_ai.operation.name EXISTS`
- Group by presets: Model, Provider, Operation type
- Aggregate presets: SUM tokens, AVG latency, COUNT by model

#### 2b. Span Tree Token Aggregation (Query-Time)

**Where:** `pkg/query-service/app/traces/tracedetail/waterfall.go` or the trace fetch API

After fetching all spans of a trace, compute aggregated token counts:

```go
// For each parent span, sum gen_ai.usage.* from all descendants
func aggregateLLMTokens(spans []Span) {
    // 1. Build parent-child tree from span_id/parent_span_id
    // 2. Walk tree bottom-up
    // 3. For each span with gen_ai.usage.input_tokens, propagate sum to parent
    // 4. Add synthetic attributes:
    //    - gen_ai.subtree.total_input_tokens
    //    - gen_ai.subtree.total_output_tokens
    //    - gen_ai.subtree.total_cost
    //    - gen_ai.subtree.llm_call_count
}
```

This is **read-time enrichment** -- no collector or schema changes needed. Raw per-span data is already in ClickHouse. The aggregation happens when the trace is displayed.

**Use case:** For agentic workflows (CrewAI, AutoGen, LangGraph), the root span shows total tokens/cost for the entire agent chain.

#### 2c. Materialized GenAI Columns (Performance Optimization)

**Where:**
1. ClickHouse migration (new materialized columns)
2. Collector exporter config (populate during write)
3. `pkg/telemetrytraces/field_mapper.go` (use materialized columns in queries)

Following the existing pattern for HTTP/DB/RPC attributes:

**Add to `indexV3Columns` in `field_mapper.go`:**
```go
"attribute_string_gen_ai$$request.model":      {Name: "attribute_string_gen_ai$$request.model", Type: schema.ColumnTypeString},
"attribute_string_gen_ai$$operation.name":      {Name: "attribute_string_gen_ai$$operation.name", Type: schema.ColumnTypeString},
"attribute_string_gen_ai$$provider.name":       {Name: "attribute_string_gen_ai$$provider.name", Type: schema.ColumnTypeString},
```

**Add corresponding exists columns:**
```go
"attribute_string_gen_ai$$request.model_exists":  {Name: "attribute_string_gen_ai$$request.model_exists", Type: schema.ColumnTypeBool},
"attribute_string_gen_ai$$operation.name_exists":  {Name: "attribute_string_gen_ai$$operation.name_exists", Type: schema.ColumnTypeBool},
"attribute_string_gen_ai$$provider.name_exists":   {Name: "attribute_string_gen_ai$$provider.name_exists", Type: schema.ColumnTypeBool},
```

This makes LLM attribute queries as fast as existing HTTP/DB queries.

---

## 6. Integration Points in Codebase

### Frontend

| File | Purpose | Phase |
|------|---------|-------|
| `frontend/src/container/SpanDetailsDrawer/SpanDetailsDrawer.tsx` | Main span detail view -- hook LLM summary here (line ~970) | 1b |
| `frontend/src/container/SpanDetailsDrawer/Attributes/Attributes.tsx` | Flat key-value attribute display -- LLM attributes currently render here | 1b |
| `frontend/src/container/SpanDetailsDrawer/utils.ts` | Span utilities -- add `isLLMSpan()`, `extractLLMMetadata()` | 1a |
| `frontend/src/container/TracesExplorer/` | Trace explorer -- add LLM filter presets | 2a |
| `frontend/src/container/QueryBuilder/` | Query builder -- add LLM-specific presets | 2a |
| `frontend/src/container/ListOfDashboard/DashboardTemplates/` | Dashboard templates -- add LLM template | 1d |
| `frontend/src/container/OnboardingV2Container/onboarding-configs/onboarding-config-with-links.json` | Onboarding config for integration listing | N/A (already has LLM entries) |

### Go Backend

| File | Purpose | Phase |
|------|---------|-------|
| `pkg/telemetrytraces/field_mapper.go` | Maps field keys to ClickHouse columns -- add materialized GenAI columns | 2c |
| `pkg/telemetrytraces/const.go` | Defines intrinsic/calculated field constants | 2c |
| `pkg/query-service/app/traces/tracedetail/waterfall.go` | Trace detail rendering -- add token aggregation | 2b |
| `pkg/query-service/app/traces/v4/query_builder.go` | Trace query building | 2a |

### Collector

| File | Purpose | Phase |
|------|---------|-------|
| `.devenv/docker/signoz-otel-collector/otel-collector-config.yaml` | Dev collector config | N/A (no changes for Phase 1) |
| `deploy/docker/otel-collector-config.yaml` | Production collector config | 2c (materialization) |

---

## 7. Summary Matrix

### Phase 1 (Frontend Only -- No Backend Changes)

| Task | Description | New Files | Modified Files |
|------|------------|-----------|---------------|
| **1a** | LLM span detection utility | None | `SpanDetailsDrawer/utils.ts` |
| **1b** | LLM span summary component | `SpanDetailsDrawer/LLMSpanSummary/LLMSpanSummary.tsx`, styles | `SpanDetailsDrawer/SpanDetailsDrawer.tsx` |
| **1c** | Cost calculator | `constants/llmPricing.ts` | Used by 1b component |
| **1d** | Pre-built LLM dashboard template | Dashboard JSON template | `DashboardTemplates/` |

### Phase 2 (Backend + Frontend)

| Task | Description | Frontend | Go Backend | Collector | ClickHouse |
|------|------------|----------|------------|-----------|------------|
| **2a** | LLM filters in trace explorer | Presets in QueryBuilder | None | None | None |
| **2b** | Span tree token aggregation | Display enriched data | Compute in trace API | None | None |
| **2c** | Materialized GenAI columns | None | `field_mapper.go` update | Exporter config | Schema migration |

### Data Availability

| Feature | Raw Data Available? | Backend Work | Frontend Work | Collector Work |
|---------|-------------------|--------------|---------------|----------------|
| LLM Span Viewer | **Yes** | None | New component | None |
| Cost Calculator | **Yes** | None | Pricing lookup | None |
| Pre-built Dashboards | **Yes** | None | Dashboard JSON | None |
| LLM Filters | **Yes** | None | Preset additions | None |
| Token Aggregation | **Partial** (per-span) | Query-time enrichment | Display | None |
| Materialized Columns | Data exists, not optimized | Schema migration | None | Config update |
| Evaluation Metrics | **No** | New table + API | New UI | None |
| Pydantic Validation | **No** | None | None | New processor |

---

## References

- SigNoz LLM Observability: https://signoz.io/docs/llm-observability/
- Traceloop Integration: https://signoz.io/docs/traceloop/
- OpenLIT Integration: https://signoz.io/docs/openlit/
- Codex Monitoring: https://signoz.io/docs/codex-monitoring/
- Pydantic Logfire Integrations: https://docs.pydantic.dev/logfire/integrations
- OpenTelemetry GenAI Semantic Conventions: https://opentelemetry.io/docs/specs/semconv/gen-ai/
- OpenTelemetry GenAI Attributes Registry: https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/
