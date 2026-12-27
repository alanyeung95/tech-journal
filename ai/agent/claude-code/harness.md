# LLM/VLM Agent Harness

A harness coordinates the model, tools, memory, and safety controls needed to complete a task. It is infrastructure around the model, not part of the model itself.

## Initial harness components

| Component | Purpose | Implementation guideline | Example for this task |
|---|---|---|---|
| Tool | Execute Python, search the web, call APIs | Use narrowly scoped tools for HTTP requests, image downloads, OCR, image analysis, search, and API calls | Download weather charts, inspect image metadata, and read official HKO forecast text |
| Memory | Maintain conversation history and task state | Separate short-term task state from durable session or run state; store provenance with facts | Remember the selected model run, chart URLs, dates, extracted observations, and intermediate conclusions |
| Context management | Decide what information to provide to the LLM | Include only relevant images and observations; summarize or discard old tool output to prevent context overflow | Send each chart with a short forecast period, location, and extraction checklist rather than every downloaded file |
| Execution loop | Repeatedly call the LLM until a task is complete | Use a bounded loop with a stop condition and a maximum step count | Download → inspect → compare → draft → validate → format |
| Error handling | Handle failed operations and retries | Retry transient network or model errors with limits; do not silently replace missing evidence with fabricated data | Retry missing chart URLs, mark unavailable charts, and fall back to official HKO text |
| Guard | Control permissions and enforce safety rules | Restrict network destinations, tool commands, file paths, credentials, and allowed operations | Only allow approved public sources and reject unsupported or unsupported weather claims |

Additional components such as a planner, observation parser, validator, or human approval step may be added when the task requires them.

## Example: 9-day Hong Kong weather forecast agent

The agent should read weather charts from [ACNF Weather Viewer](https://acnf.weather.gov.hk/Viewer/) and official HKO pages, then generate a concise 9-day forecast for human review.

| Component | Purpose | Example responsibility |
|---|---|---|
| Planner | Decide what steps and observations are needed | Select relevant forecast run times and charts covering the 9-day period |
| VLM interface | Send images and prompts to the vision-language model | Ask the VLM to identify pressure systems, monsoon flow, cloud bands, rain areas, wind, and temperature signals |
| Observation parser | Convert model and tool output into structured data | Parse output into typed JSON or Pydantic objects and reject malformed observations |
| State/store | Persist intermediate task results | Save chart downloads, raw tool results, extracted observations, and final text with timestamps and source URLs |
| Fact checker/validator | Verify the result against evidence | Compare dates, locations, and meteorological claims against extracted observations and official sources |
| Human approval | Review high-impact or public-facing output | Have a forecaster verify the 9-day summary before publication |
| Output formatter | Produce the final human-readable result | Convert structured observations into an HKO-style narrative with explicit forecast dates and source references |

## Suggested execution flow

```text
1. Search official and approved chart sources.
2. Determine the latest model run and required forecast times.
3. Download or fetch the charts.
4. Validate image availability and model-run date.
5. Extract meteorological observations into structured data.
6. Compare consecutive charts for trends.
7. Draft the 9-day summary.
8. Validate every date, location, and trend against the evidence.
9. Send the summary for human review or publish it through an approved channel.
```

## Structured observation example

```json
{
  "model_run": "2026-12-27T00:00:00+08:00",
  "valid_time": "2026-12-28T00:00:00+08:00",
  "region": "Hong Kong and coastal Guangdong",
  "circulation": "winter monsoon",
  "cloud": "cloud band increasing",
  "precipitation": "isolated chance of rain",
  "temperature_trend": "falling",
  "confidence": "medium",
  "source_url": "https://acnf.weather.gov.hk/Viewer/nwpviewer/charts/hko/2026122700/hko_SFPNPPWD0_2026122700N.png"
}
```

## Example guardrails

- Use official HKO and approved meteorological sources as the source of truth.
- Do not invent chart data that could not be downloaded or interpreted.
- Include uncertainty and avoid absolute language when chart confidence is low.
- Do not issue warnings or emergency advice unless the task is explicitly configured for it.
- Preserve source URLs and chart run times in the final result or audit trail.
- Require forecaster review before using generated text for public weather advice.

## Example final prompt

```text
Read the provided forecast charts and official HKO forecast text.
Generate a concise 9-day Hong Kong forecast summary.
Compare conditions by valid date, summarize temperature, wind, cloud, and rain trends,
and do not add any fact not supported by the supplied evidence.
Cite the chart run time and official source URL in the structured audit output.
```
