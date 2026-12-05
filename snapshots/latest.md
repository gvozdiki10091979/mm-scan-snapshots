# MM Scan Shadow Snapshot
Generated: 2026-12-05T06:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 281.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-05T05:10:28+0000 (#2318 MRVLUSDT SHORT, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-04T06:00:01Z → 2026-12-05T06:00:01Z)
- New signals: 19 (LONG 4 / SHORT 15)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 19
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 281.0h, restarts: 12
- Last closer: 2026-12-05T03:00:56Z
- Last backfill: 2026-12-05T05:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 3

## Health 7d (window: 2026-11-28T06:00:01Z → 2026-12-05T06:00:01Z)
- New signals: 106 (~15.1/day)
- Closed: 84 (TP 64, SL 17, SL→rev 0, Sideways 3, N/A 0)
- Ongoing: 22
- TP rate 7d: 79.0%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2318
- Closed: 2296 (TP_clean 1204, SL_clean 789, SL→reverse 0, Sideways 303, N/A 0)
- Ongoing (<24h): 22
- TP rate: 60.4% decided (TP/(TP+SL)) · 52.4% pointwise (excl N/A)

## Shadow Journal FULL (historical 12.05–12.06)
- Total: 761
- Closed: 755 (ongoing 6, N/A 14)
- TP rate: 54.1% pointwise (excl N/A) · 58.8% decided (TP/(TP+SL))
- Segment A (pre-v4, <19.05): n=410, decided TP rate 55.4%
- Segment B (v4, ≥19.05): n=351, decided TP rate 62.5%

## Pre-reg вердикты (frozen, manually maintained, last 2026-06-12; validated 99.2% shadow)
- H016a: 🟢 ПОДТВЕРЖДЕНА (N=20, точечная 83%)
- H016b: 🔴 ОПРОВЕРГНУТА (N=20, 33%)
- H016c: 🟡 НЕОПРЕДЕЛЁННО + 🔴 АРХИТЕКТУРНО (N=14, 50%)
- milestone_N300: 🟡 ПОГРАНИЧНЫЙ (60.2% v17_13)

## Active H016a context (architect, frozen)
- TRUE кейсов: 14/15
- Точечная SL_clean rate: 42.9%

## Last 50 signals (live)
| # | Date | Time | Ticker | Side | Финал | Conf |
|---|------|------|--------|------|-------|------|
| 2318 | 05.12 | 08:10 | MRVLUSDT | SHORT | ongoing | осторожно 68% |
| 2317 | 05.12 | 06:35 | SOXSUSDT | LONG | ongoing | осторожно 61% |
| 2316 | 05.12 | 05:38 | INTCUSDT | SHORT | ongoing | осторожно 66% |
| 2315 | 05.12 | 04:00 | INTWUSDT | SHORT | ongoing | осторожно 66% |
| 2314 | 05.12 | 03:38 | SPCXUSDT | SHORT | ongoing | осторожно 62% |
| 2313 | 05.12 | 02:37 | SKHYNIXUSDT | SHORT | ongoing | осторожно 61% |
| 2312 | 04.12 | 23:04 | TSMUSDT | SHORT | ongoing | осторожно 63% |
| 2311 | 04.12 | 22:31 | QNTXUSDT | LONG | ongoing | осторожно 67% |
| 2310 | 04.12 | 18:32 | SSVUSDT | SHORT | ongoing | осторожно 66% |
| 2309 | 04.12 | 15:41 | NVDAUSDT | SHORT | ongoing | осторожно 66% |
| 2308 | 04.12 | 15:05 | CRWDUSDT | LONG | ongoing | осторожно 65% |
| 2307 | 04.12 | 15:03 | SKDDUSDT | SHORT | ongoing | осторожно 63% |
| 2306 | 04.12 | 13:36 | ETCUSDT | SHORT | ongoing | осторожно 66% |
| 2305 | 04.12 | 13:32 | ARBUSDT | LONG | ongoing | осторожно 62% |
| 2304 | 04.12 | 13:11 | LDOUSDT | SHORT | ongoing | осторожно 62% |
| 2303 | 04.12 | 12:31 | EULUSDT | SHORT | ongoing | осторожно 70% |
| 2302 | 04.12 | 10:37 | PORTALUSDT | SHORT | ongoing | осторожно 83% |
| 2301 | 04.12 | 10:07 | SKDDUSDT | SHORT | ongoing | осторожно 71% |
| 2300 | 04.12 | 09:05 | MRNAUSDT | SHORT | ongoing | осторожно 66% |
| 2299 | 04.12 | 08:02 | SAHARAUSDT | LONG | ongoing | осторожно 68% |
| 2298 | 04.12 | 07:08 | BNBUSDT | SHORT | ongoing | осторожно 88% |
| 2297 | 04.12 | 06:01 | SKUUUSDT | LONG | ongoing | осторожно 65% |
| 2296 | 04.12 | 05:40 | AXSUSDT | SHORT | TP_clean | осторожно 74% |
| 2295 | 04.12 | 05:39 | ETCUSDT | SHORT | TP_clean | осторожно 60% |
| 2294 | 04.12 | 03:05 | LDOUSDT | SHORT | TP_clean | осторожно 65% |
| 2293 | 04.12 | 03:04 | BLESSUSDT | SHORT | TP_clean | входить 85% |
| 2292 | 04.12 | 02:01 | SKDDUSDT | SHORT | TP_clean | осторожно 63% |
| 2291 | 04.12 | 00:40 | LITUSDT | SHORT | TP_clean | осторожно 70% |
| 2290 | 04.12 | 00:06 | CLUSDT | SHORT | TP_clean | осторожно 60% |
| 2289 | 03.12 | 22:38 | APEUSDT | SHORT | TP_clean | входить 90% |
| 2288 | 03.12 | 20:37 | CAKEUSDT | SHORT | TP_clean | осторожно 62% |
| 2287 | 03.12 | 20:35 | XRPUSDT | SHORT | TP_clean | осторожно 81% |
| 2286 | 03.12 | 20:34 | ETHFIUSDT | LONG | SL_clean | осторожно 66% |
| 2285 | 03.12 | 18:39 | DOTUSDT | SHORT | TP_clean | осторожно 71% |
| 2284 | 03.12 | 18:31 | PNUTUSDT | LONG | SL_clean | осторожно 60% |
| 2283 | 03.12 | 17:34 | ATUSDT | SHORT | TP_clean | входить 80% |
| 2282 | 03.12 | 11:34 | DOTUSDT | SHORT | TP_clean | осторожно 76% |
| 2281 | 03.12 | 08:33 | VANAUSDT | SHORT | TP_clean | осторожно 67% |
| 2280 | 03.12 | 07:09 | 1000BONKUSDT | LONG | SL_clean | осторожно 63% |
| 2279 | 03.12 | 05:36 | ETCUSDT | SHORT | TP_clean | осторожно 62% |
| 2278 | 03.12 | 03:35 | VANAUSDT | LONG | TP_clean | осторожно 78% |
| 2277 | 03.12 | 02:01 | MEMEUSDT | LONG | TP_clean | осторожно 67% |
| 2276 | 03.12 | 01:30 | RIVERUSDT | SHORT | SL_clean | осторожно 62% |
| 2275 | 02.12 | 23:08 | BLUAIUSDT | LONG | TP_clean | осторожно 69% |
| 2274 | 02.12 | 22:01 | SNXXUSDT | LONG | TP_clean | осторожно 61% |
| 2273 | 02.12 | 21:11 | SQQQUSDT | SHORT | SL_clean | осторожно 80% |
| 2272 | 02.12 | 19:30 | SAHARAUSDT | LONG | TP_clean | осторожно 61% |
| 2271 | 02.12 | 15:02 | ANIMEUSDT | LONG | TP_clean | осторожно 62% |
| 2270 | 02.12 | 10:10 | HYPEUSDT | SHORT | TP_clean | осторожно 72% |
| 2269 | 02.12 | 10:09 | TAOUSDT | SHORT | TP_clean | осторожно 63% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-06 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-05 06:30 UTC
- mmscan-snapshot: next run 2026-12-05 12:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
