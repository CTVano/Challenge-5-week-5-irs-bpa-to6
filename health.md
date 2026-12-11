# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.1333 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.017 | per second |
| Latency P50 (chart: Latency, p50) | 3 | ms |
| Latency P99 (chart: Latency, p99) | 4 | ms |

Failures I caused on purpose: 3 of my 20 calls, sent between 14:56:03 and 14:56:05 UTC on 2026-12-11: call 4 (a wrong token, status 401), call 11 (a required field left out, status 400) and call 17 (a timeout far too short, no status). Each returned "no score now".

Share of my unbroken calls that failed: 0% (0 of 17; all 17 returned status 200 with a score).

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0% of my own unbroken calls failed (the limit is no more than 15%), and the chart's P99 latency of 4 ms is far under the 30,000 ms limit. My 3 failures were broken on purpose on my side (a wrong token, a missing field, a too-short timeout), so they say nothing about the endpoint's health.
