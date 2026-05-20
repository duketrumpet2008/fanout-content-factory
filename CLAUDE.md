# Fanout Content Factory

## What this is

A marketing automation system that identifies AI search citation gaps and generates AEO-optimized content to fill them — at a scale no human team could match manually.

**The core loop:**
1. Pull prompt volumes and fanout query expansions from Profound's API
2. Cross-reference against which prompts are already citing the client domain
3. Surface the highest-priority gaps (high volume, many fanout paths, zero citations)
4. Generate AEO-optimized content drafts targeting each gap
5. Write everything to an output queue (Airtable) for review and publishing

**Why it matters:** When a user asks an AI model a question, the model expands it into multiple sub-queries (fanouts). ChatGPT averages 2 fanout paths per prompt; Google AI Mode averages ~9. Brands track top-level prompts but are blind to the fanout layer. This system finds and fills that blind spot automatically.

---

## Architecture

```
src/
├── profound.py      # Profound API client — all API calls live here
├── gap_finder.py    # Phase 1: gap discovery (volumes + fanouts + citations)
├── analyzer.py      # Phase 2: citation supply chain analysis per gap
├── generator.py     # Phase 3: Claude API content generation per gap
├── queue.py         # Phase 4: Airtable output queue writer
└── orchestrator.py  # Main runner — wires all phases together
prompts/
└── content_gen.md   # System prompt for AEO content generation
```

---

## Profound API Reference

**Base URL:** `https://api.tryprofound.com`
**Auth:** Header `X-API-Key: <key>` on every request
**Rate limit:** 600 requests/hour. Check `X-RateLimit-Remaining` header.
**API is in beta** — access is on-request from Profound's support team.

### Response format (all endpoints)

Array-based, position-mapped. Parse like this:

```python
def parse_rows(data: dict) -> list[dict]:
    dims = data.get("dimensions", [])
    metrics = data.get("metrics", [])
    fields = dims + metrics
    return [dict(zip(fields, row)) for row in data.get("rows", [])]
```

Response also includes `info.total_rows` and echoed query parameters.

### Date parameters

- Field names: `start_date`, `end_date` (in POST body)
- Format: `YYYY-MM-DD` (recommended)
- Timezone: without suffix = interpreted as EST, auto-converted to UTC
- Range is inclusive on both ends

---

### Endpoint 1: POST /v1/prompt-volumes/volume

Returns estimated prompt volume for keywords across AI platforms.

```python
payload = {
    "dimensions": ["keyword", "platform"],  # keyword = prompt text
    "metrics": ["volume", "change"],
    "filters": {
        "Keyword": ["<your keyword>"],      # filter to prompts containing this
        # Optional filters:
        # "Platform": ["ChatGPT", "Perplexity", "Gemini"],
        # "CountryCode": ["US"],
        # "MatchingType": ["broad"],         # exact | broad | phrase
        # "Frequency": ["weekly"],           # daily | weekly | monthly
    },
    "start_date": "2026-04-15",
    "end_date": "2026-05-15",
}
```

**Available dimensions:** `keyword`, `date`, `platform`, `country_code`, `matching_type`, `frequency`
**Available metrics:** `volume` (estimated count), `change` (period-over-period)
**Max rows:** 50,000 per request

**Note:** `volume` is an estimate from a licensed consumer panel (400M+ conversations). Not an exact count. `frequency` bucket definitions (daily/weekly/monthly thresholds) are not publicly disclosed.

---

### Endpoint 2: POST /v1/reports/query-fanouts

Returns how AI systems expand a single prompt into multiple sub-queries.

```python
payload = {
    "dimensions": ["prompt", "query", "model"],
    "metrics": ["fanouts_per_execution", "total_fanouts", "share"],
    "filters": {},   # prompt_type filter exists but valid values not documented
    "start_date": "2026-04-15",
    "end_date": "2026-05-15",
}
```

**Available dimensions:** `prompt`, `query`, `model`, `region`, `date`
**Available metrics:**
- `fanouts_per_execution` — average sub-queries generated per prompt run
- `total_fanouts` — total expansion events in period
- `share` — this fanout's share of total expansion volume for the parent prompt

**Key benchmarks:**
- ChatGPT: avg 2 fanouts/execution
- Meta AI, Perplexity: avg 1 fanout/execution
- Google AI Mode: avg ~9 fanouts/execution (highest of any platform)

**Note:** `prompt` = the original user query; `query` = the expanded sub-query the AI generates internally. The methodology for observing fanouts is a confirmed disclosure gap — Profound doesn't publicly explain how they capture fanout events.

---

### Endpoint 3: GET /v1/prompt-volumes/citation-prompts

Returns which prompts are currently driving citation traffic to a specific domain.

```python
params = {"input_domain": "example.com"}  # no protocol, no trailing slash
# Min 3 chars, max 253 chars
response = requests.get(
    "https://api.tryprofound.com/v1/prompt-volumes/citation-prompts",
    headers={"X-API-Key": api_key},
    params=params
)
```

Returns the same array-based format. Parse with `parse_rows()`.

---

### Error handling

```python
# Rate limit
if response.status_code == 429:
    reset_time = response.headers.get("X-RateLimit-Reset")
    # wait until reset_time (Unix timestamp)

# Auth failure
if response.status_code == 401:
    # API key missing, expired, or incorrect

# Standard
response.raise_for_status()
```

---

## AEO Content Generation — Principles

These come from Profound's methodology. Bake them into the generation system prompt.

**The Three Gates** (every generated page must pass all three):
1. **Fetchable** — no JS rendering required, not paywalled, indexable
2. **Chosen** — URL and title directly match the target query's intent
3. **Extractable** — answer is in clean text, not images or charts; no buried lede

**What wins citations (from research data):**
- Semantic URL slugs get +11.4% more citations than non-semantic equivalents
- FAQ structure increases extractability
- Direct answer in first paragraph — don't bury the lede
- Platform differences matter: ChatGPT cites differently than Perplexity; generate for the platform driving the gap

**Content format by intent type:**
- Commercial (awareness/consideration): comparison pages, "best X for Y" listicles
- Informational (how-to): step-by-step guides with numbered structure
- Informational (comparison): side-by-side tables with clear verdict
- Informational (definition): direct-answer opening, then depth

**Citation decay context:** 40–59% of cited URLs rotate out within 30 days. Generated content should be written to be durable and updateable, not time-sensitive.

---

## Output Queue — Airtable Schema

Each generated content asset goes to an Airtable base with these fields:

| Field | Type | Notes |
|---|---|---|
| Target Query | Single line text | The fanout sub-query this content targets |
| Parent Prompt | Single line text | The original user prompt it came from |
| Platform | Single line text | Which AI platform is generating this fanout |
| Volume | Number | Estimated prompt volume |
| Gap Score | Number | volume × fanout_count |
| Recommended Format | Single line text | FAQ / how-to / comparison / listicle |
| Suggested URL Slug | Single line text | Semantic, keyword-rich |
| Content Draft | Long text | Full generated draft |
| Status | Single select | Needs Review / Approved / Published |
| Created | Date | Auto |

---

## Environment variables

```
PROFOUND_API_KEY=        # from Profound Settings → API Keys
ANTHROPIC_API_KEY=       # from Anthropic console
AIRTABLE_API_KEY=        # from Airtable account → API
AIRTABLE_BASE_ID=        # from Airtable base URL
AIRTABLE_TABLE_NAME=     # name of the content queue table
```

---

## Build order

Build and test in this sequence — each phase depends on the previous:

1. `src/profound.py` — API client with all three endpoints + error handling
2. `src/gap_finder.py` — gap discovery logic using the client
3. `src/generator.py` — Claude API content generation for a single gap
4. `src/queue.py` — Airtable write for a single record
5. `src/orchestrator.py` — wire phases 1→2→3→4 into a single run

Test each module independently before wiring together.

---

## Key constraints

- Profound API rate limit: 600 req/hr. With 3 calls per run, that's 200 runs/hr — no issue.
- Airtable free tier: 1,200 records/base. Use a dedicated base for this project.
- Claude API: use `claude-haiku-4-5-20251001` for content generation — it's fast and cheap enough to run at scale. Switch to `claude-sonnet-4-6` for higher quality when needed.
- Keep all client data out of committed code. Use `.env` for credentials, never hardcode.

---

## Current status

- [ ] `src/profound.py` — not started
- [ ] `src/gap_finder.py` — not started (reference implementation exists at `../aeo-gap-finder/gap_finder.py`)
- [ ] `src/analyzer.py` — not started
- [ ] `src/generator.py` — not started
- [ ] `src/queue.py` — not started
- [ ] `src/orchestrator.py` — not started
- [ ] `prompts/content_gen.md` — not started
