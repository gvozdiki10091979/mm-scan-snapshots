# MM Scan Shadow Snapshot
Generated: 2026-12-08T12:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 359.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-08T08:38:28+0000 (#2372 1000PEPEUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-07T12:00:01Z → 2026-12-08T12:00:01Z)
- New signals: 13 (LONG 7 / SHORT 6)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 13
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 359.0h, restarts: 12
- Last closer: 2026-12-08T03:00:46Z
- Last backfill: 2026-12-08T11:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 8

## Health 7d (window: 2026-12-01T12:00:01Z → 2026-12-08T12:00:01Z)
- New signals: 111 (~15.9/day)
- Closed: 90 (TP 57, SL 26, SL→rev 0, Sideways 7, N/A 0)
- Ongoing: 21
- TP rate 7d: 68.7%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2372
- Closed: 2351 (TP_clean 1232, SL_clean 809, SL→reverse 0, Sideways 310, N/A 0)
- Ongoing (<24h): 21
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
| 2372 | 08.12 | 11:38 | 1000PEPEUSDT | LONG | ongoing | осторожно 67% |
| 2371 | 08.12 | 11:32 | CSOPSKHYNIX2LUSDT | SHORT | ongoing | входить 90% |
| 2370 | 08.12 | 08:40 | BCHUSDT | LONG | ongoing | осторожно 60% |
| 2369 | 08.12 | 08:04 | BTWUSDT | SHORT | ongoing | осторожно 74% |
| 2368 | 08.12 | 06:33 | WLDUSDT | LONG | ongoing | осторожно 60% |
| 2367 | 08.12 | 05:37 | SOXLUSDT | SHORT | ongoing | осторожно 65% |
| 2366 | 08.12 | 03:31 | WLFIUSDT | LONG | ongoing | осторожно 61% |
| 2365 | 08.12 | 01:00 | BTWUSDT | SHORT | ongoing | входить 85% |
| 2364 | 08.12 | 00:30 | USELESSUSDT | LONG | ongoing | осторожно 75% |
| 2363 | 08.12 | 00:01 | EULUSDT | SHORT | ongoing | осторожно 66% |
| 2362 | 07.12 | 22:03 | MEMEUSDT | SHORT | ongoing | осторожно 70% |
| 2361 | 07.12 | 21:05 | TRUMPUSDT | LONG | ongoing | осторожно 61% |
| 2360 | 07.12 | 19:02 | SOPHUSDT | LONG | ongoing | осторожно 69% |
| 2359 | 07.12 | 14:03 | THEUSDT | LONG | ongoing | осторожно 65% |
| 2358 | 07.12 | 14:02 | AZTECUSDT | LONG | ongoing | входить 83% |
| 2357 | 07.12 | 13:07 | WLDUSDT | LONG | ongoing | осторожно 61% |
| 2356 | 07.12 | 12:10 | SKHYNIXUSDT | SHORT | ongoing | осторожно 70% |
| 2355 | 07.12 | 08:01 | ZHIPUUSDT | SHORT | ongoing | осторожно 63% |
| 2354 | 07.12 | 07:39 | TQQQUSDT | SHORT | ongoing | осторожно 62% |
| 2353 | 07.12 | 07:33 | SAMSUNGUSDT | SHORT | ongoing | осторожно 62% |
| 2352 | 07.12 | 07:03 | FIGHTUSDT | SHORT | ongoing | осторожно 64% |
| 2351 | 07.12 | 02:03 | SKHYNIXUSDT | SHORT | TP_clean | осторожно 65% |
| 2350 | 07.12 | 01:07 | ERAUSDT | LONG | SL_clean | осторожно 60% |
| 2349 | 06.12 | 21:31 | APEUSDT | SHORT | TP_clean | осторожно 66% |
| 2348 | 06.12 | 18:31 | PONSUSDT | SHORT | SL_clean | осторожно 63% |
| 2347 | 06.12 | 16:04 | BTWUSDT | SHORT | SL_clean | осторожно 69% |
| 2346 | 06.12 | 14:31 | ESPORTSUSDT | SHORT | SL_clean | осторожно 75% |
| 2345 | 06.12 | 13:00 | XVGUSDT | LONG | TP_clean | осторожно 67% |
| 2344 | 06.12 | 12:31 | ALGOUSDT | LONG | SL_clean | осторожно 64% |
| 2343 | 06.12 | 07:07 | ESPORTSUSDT | SHORT | SL_clean | осторожно 60% |
| 2342 | 06.12 | 03:31 | MEMEUSDT | SHORT | TP_clean | осторожно 68% |
| 2341 | 06.12 | 03:11 | FARTCOINUSDT | SHORT | SL_clean | осторожно 66% |
| 2340 | 06.12 | 01:32 | HYPEUSDT | SHORT | SL_clean | осторожно 72% |
| 2339 | 06.12 | 00:02 | CKBUSDT | LONG | TP_clean | осторожно 75% |
| 2338 | 05.12 | 23:31 | ZKUSDT | SHORT | SL_clean | осторожно 61% |
| 2337 | 05.12 | 22:32 | RIVERUSDT | SHORT | TP_clean | осторожно 69% |
| 2336 | 05.12 | 21:34 | VANAUSDT | SHORT | TP_clean | осторожно 66% |
| 2335 | 05.12 | 20:40 | PONSUSDT | SHORT | TP_clean | осторожно 76% |
| 2334 | 05.12 | 20:39 | ESPORTSUSDT | SHORT | TP_clean | входить 83% |
| 2333 | 05.12 | 18:34 | GALAUSDT | SHORT | SL_clean | осторожно 69% |
| 2332 | 05.12 | 18:02 | BMNRUSDT | SHORT | SL_clean | осторожно 60% |
| 2331 | 05.12 | 17:38 | HUSDT | SHORT | TP_clean | входить 82% |
| 2330 | 05.12 | 17:38 | ETHUSDT | SHORT | TP_clean | осторожно 64% |
| 2329 | 05.12 | 17:31 | MSTUUSDT | SHORT | TP_clean | осторожно 63% |
| 2328 | 05.12 | 16:39 | FARTCOINUSDT | SHORT | TP_clean | осторожно 78% |
| 2327 | 05.12 | 16:37 | IRENUSDT | SHORT | SL_clean | осторожно 62% |
| 2326 | 05.12 | 15:39 | LITUSDT | SHORT | TP_clean | осторожно 65% |
| 2325 | 05.12 | 15:38 | FOGOUSDT | SHORT | TP_clean | осторожно 63% |
| 2324 | 05.12 | 15:03 | ZEREBROUSDT | LONG | SL_clean | осторожно 60% |
| 2323 | 05.12 | 13:33 | BIGTIMEUSDT | LONG | SL_clean | осторожно 67% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-09 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-08 12:30 UTC
- mmscan-snapshot: next run 2026-12-08 18:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
