# LLM/VLM Agent Harness

A harness coordinates the model, tools, memory, context, execution, error recovery, and safety controls needed to complete a task. It is infrastructure around the model, not part of the model itself.

## Initial harness components

| Component          | Purpose                                                                          | Runtime infrastructure typically required                                                                                                      |
| ------------------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Tool               | Execute Python, search the web, call APIs, and perform other external operations | Tool registration and schemas, typed adapters, API clients, sandboxed command execution, network allowlists, and permission checks             |
| Memory             | Maintain conversation history and task state across steps or sessions            | Short-term state storage, persistent database or files, retention policy, retrieval, and provenance tracking                                   |
| Context management | Decide what information to provide to the LLM                                    | Token and image-budget policies, relevance ranking, summarization, retrieval, context window construction, and eviction rules                  |
| Execution loop     | Repeatedly invoke the model and tools until a task is complete                   | Agent runner, bounded step scheduler, stop conditions, branch handling, timeouts, and result aggregation                                       |
| Error handling     | Handle failed operations and retries                                             | Structured error types, retry limits, exponential backoff, fallbacks, dead-letter or failure state, and audit logs                             |
| Guard              | Control permissions and enforce safety rules                                     | Sandbox boundaries, OS and API permissions, domain/file allowlists, credential isolation, policy enforcement, approval gates, and audit trails |

## Example: 9-day Hong Kong weather forecast agent

The agent reads weather charts from [ACNF Weather Viewer](https://acnf.weather.gov.hk/Viewer/) and official HKO pages, then generates a concise 9-day forecast for human review.

| Harness component  | Example for this task                                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Tool               | Download chart PNGs, read image metadata, inspect official HKO forecast text, and call image-analysis or OCR tools                         |
| Memory             | Remember the selected model run, chart URLs, dates, extracted observations, and intermediate conclusions                                   |
| Context management | Send only relevant charts and observations for the required forecast period; summarize or discard old tool output                          |
| Execution loop     | Plan → download → inspect → compare → draft → validate → format                                                                            |
| Error handling     | Retry missing chart URLs or transient tool failures; mark unavailable charts and fall back to official HKO text                            |
| Guard              | Restrict network destinations and file access, preserve source URLs, require authorized publishing, and prevent unsupported weather claims |

## Additional task components

A forecast application may also require components beyond the initial six:

| Component              | Purpose in this example                                                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Planner                | Select forecast run times and charts covering the 9-day period                                                                                          |
| VLM interface          | Send images and prompts to the vision-language model to identify pressure systems, monsoon flow, cloud bands, rain areas, wind, and temperature signals |
| Observation parser     | Convert model and tool output into structured JSON or typed objects and reject malformed observations                                                   |
| State/store            | Save chart downloads, raw tool results, extracted observations, and final text with timestamps and source URLs                                          |
| Fact checker/validator | Compare dates, locations, and meteorological claims against extracted observations and official sources                                                 |
| Human approval         | Have a forecaster verify the 9-day summary before publication                                                                                           |
| Output formatter       | Convert structured observations into an HKO-style narrative with explicit forecast dates and source references                                          |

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
