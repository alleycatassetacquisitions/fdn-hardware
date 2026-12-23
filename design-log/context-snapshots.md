# Context snapshots

Owner: `/schematic-review`. Proves each review ran against a **fresh** dump of the **saved** schematic.

Append a row every time `dump-design-context` runs. If the schematic mtime is newer than the dump, the review is stale — re-dump.

| Dump (UTC) | Schematic mtime | Fresh? | Components | Nets | Open questions | Review |
|------------|-----------------|--------|-----------|------|----------------|--------|
| 2026-12-21T05:49:17Z | 2026-12-20 23:49 | yes | 22 | 15 | 17 | reviews/2026-12-20.md |
| 2026-12-21T05:57:30Z | 2026-12-20 23:57 | yes | 22 | 14 | 17 | reviews/2026-12-20-2.md |
| 2026-12-21T06:14:56Z | 2026-12-21 00:14 | yes | 38 | 22 | 17 | reviews/2026-12-21.md |
| 2026-12-21T06:18:53Z | 2026-12-21 00:18 | yes | 38 | 22 | 17 | reviews/2026-12-21-2.md |

Dump timestamp comes from `design-context/manifest.yaml` (`generatedAt`); counts come from the step output.
| 2026-12-21T22:57:58Z | 2026-12-21 16:57 | yes | 83 | 141 | 20 | reviews/2026-12-21-3.md |
| 2026-12-21T23:23:26Z | 2026-12-21 17:23 | yes | 88 | 133 | 18 | reviews/2026-12-21-3.md |
| 2026-12-21T23:56:35Z | 2026-12-21 17:56 | yes | 89 | 140 | 18 | reviews/2026-12-21-4.md |
| 2026-12-22T00:03:15Z | 2026-12-21 18:03 | yes | 89 | 135 | 18 | reviews/2026-12-21-5.md |
| 2026-12-22T00:12:04Z | 2026-12-21 18:11 | yes | 91 | 136 | 22 | reviews/2026-12-21-6.md |
| 2026-12-22T01:22:29Z | 2026-12-21 19:22 | yes | 91 | 134 | 19 | reviews/2026-12-21-7.md |
| 2026-12-22T01:23:15Z | 2026-12-21 19:23 | yes | 129 | 212 | 21 | reviews/2026-12-21-8.md |
| 2026-12-22T01:48:42Z | 2026-12-21 19:48 | yes | 133 | 209 | 22 | reviews/2026-12-21-9.md |
| 2026-12-22T02:04:21Z | 2026-12-21 20:04 | yes | 136 | 216 | 27 | reviews/2026-12-21-10.md |
| 2026-12-22T02:43:41Z | 2026-12-21 20:43 | yes | 155 | 258 | 28 | reviews/2026-12-21-11.md |
| 2026-12-22T02:48:46Z | 2026-12-21 20:48 | yes | 155 | 257 | 28 | reviews/2026-12-21-12.md |
| 2026-12-22T03:02:44Z | 2026-12-21 21:02 | yes | 155 | 258 | 28 | reviews/2026-12-21-13.md |
| 2026-12-22 | dump-design-context before uv-sensor review | generatedAt 2026-12-22T08:32:03Z |
| 2026-12-22 | dump-design-context before ambient-temp review | generatedAt 2026-12-22T08:42:07Z |
| 2026-12-22 | dump-design-context ambient-temp re-review | generatedAt 2026-12-22T08:44:05Z |
| 2026-12-22 | dump-design-context before display-board review | generatedAt 2026-12-22T09:59:47Z |
| 2026-12-22 | dump-design-context before display-board re-review | generatedAt 2026-12-22T10:04Z |
