# MM Scan Shadow Snapshot
Generated: 2026-12-10T12:00:02Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 407.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-10T11:41:02+0000 (#2401 MARSCOINUSDT SHORT, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-09T12:00:02Z → 2026-12-10T12:00:02Z)
- New signals: 17 (LONG 10 / SHORT 7)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 17
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 407.0h, restarts: 12
- Last closer: 2026-12-10T03:00:47Z
- Last backfill: 2026-12-10T11:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 3

## Health 7d (window: 2026-12-03T12:00:02Z → 2026-12-10T12:00:02Z)
- New signals: 119 (~17.0/day)
- Closed: 99 (TP 55, SL 33, SL→rev 0, Sideways 11, N/A 0)
- Ongoing: 20
- TP rate 7d: 62.5%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2401
- Closed: 2381 (TP_clean 1247, SL_clean 820, SL→reverse 0, Sideways 314, N/A 0)
- Ongoing (<24h): 20
- TP rate: 60.3% decided (TP/(TP+SL)) · 52.4% pointwise (excl N/A)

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
| 2401 | 10.12 | 14:41 | MARSCOINUSDT | SHORT | ongoing | осторожно 78% |
| 2400 | 10.12 | 09:31 | CKBUSDT | SHORT | ongoing | осторожно 61% |
| 2399 | 10.12 | 07:08 | BTCUSDT | SHORT | ongoing | осторожно 72% |
| 2398 | 10.12 | 06:06 | SKHYUSDT | LONG | ongoing | осторожно 61% |
| 2397 | 10.12 | 05:36 | CXMTUSDT | LONG | ongoing | осторожно 63% |
| 2396 | 10.12 | 04:33 | KORUUSDT | LONG | ongoing | осторожно 61% |
| 2395 | 10.12 | 04:31 | SOXLUSDT | SHORT | ongoing | осторожно 66% |
| 2394 | 10.12 | 04:04 | TSMUSDT | LONG | ongoing | осторожно 64% |
| 2393 | 10.12 | 03:37 | ETHUSDT | LONG | ongoing | осторожно 60% |
| 2392 | 10.12 | 02:04 | MUUUSDT | LONG | ongoing | осторожно 65% |
| 2391 | 10.12 | 01:32 | ALGOUSDT | SHORT | ongoing | осторожно 65% |
| 2390 | 09.12 | 23:05 | PORTALUSDT | LONG | ongoing | осторожно 69% |
| 2389 | 09.12 | 20:42 | NETUSDT | LONG | ongoing | осторожно 60% |
| 2388 | 09.12 | 18:33 | CKBUSDT | SHORT | ongoing | осторожно 61% |
| 2387 | 09.12 | 17:02 | WETUSDT | LONG | ongoing | осторожно 68% |
| 2386 | 09.12 | 16:34 | TREEUSDT | LONG | ongoing | осторожно 60% |
| 2385 | 09.12 | 15:04 | CBRSUSDT | SHORT | ongoing | осторожно 63% |
| 2384 | 09.12 | 12:35 | ZHONGJIUSDT | SHORT | ongoing | осторожно 62% |
| 2383 | 09.12 | 12:04 | PORTALUSDT | LONG | ongoing | осторожно 67% |
| 2382 | 09.12 | 09:35 | WDCUSDT | SHORT | ongoing | осторожно 70% |
| 2381 | 09.12 | 05:06 | ATOMUSDT | SHORT | Sideways | осторожно 62% |
| 2380 | 09.12 | 02:38 | MEMEUSDT | SHORT | SL_clean | осторожно 62% |
| 2379 | 09.12 | 02:08 | WDCUSDT | SHORT | SL_clean | осторожно 62% |
| 2378 | 09.12 | 01:01 | ICNTUSDT | SHORT | TP_clean | осторожно 73% |
| 2377 | 08.12 | 23:33 | ATOMUSDT | SHORT | Sideways | осторожно 62% |
| 2376 | 08.12 | 22:36 | CLUSDT | LONG | Sideways | осторожно 64% |
| 2375 | 08.12 | 21:34 | EVAAUSDT | SHORT | SL_clean | осторожно 68% |
| 2374 | 08.12 | 19:04 | EDENUSDT | LONG | TP_clean | осторожно 66% |
| 2373 | 08.12 | 19:02 | ZROUSDT | SHORT | SL_clean | осторожно 66% |
| 2372 | 08.12 | 11:38 | 1000PEPEUSDT | LONG | TP_clean | осторожно 67% |
| 2371 | 08.12 | 11:32 | CSOPSKHYNIX2LUSDT | SHORT | TP_clean | входить 90% |
| 2370 | 08.12 | 08:40 | BCHUSDT | LONG | TP_clean | осторожно 60% |
| 2369 | 08.12 | 08:04 | BTWUSDT | SHORT | TP_clean | осторожно 74% |
| 2368 | 08.12 | 06:33 | WLDUSDT | LONG | Sideways | осторожно 60% |
| 2367 | 08.12 | 05:37 | SOXLUSDT | SHORT | SL_clean | осторожно 65% |
| 2366 | 08.12 | 03:31 | WLFIUSDT | LONG | TP_clean | осторожно 61% |
| 2365 | 08.12 | 01:00 | BTWUSDT | SHORT | SL_clean | входить 85% |
| 2364 | 08.12 | 00:30 | USELESSUSDT | LONG | TP_clean | осторожно 75% |
| 2363 | 08.12 | 00:01 | EULUSDT | SHORT | TP_clean | осторожно 66% |
| 2362 | 07.12 | 22:03 | MEMEUSDT | SHORT | TP_clean | осторожно 70% |
| 2361 | 07.12 | 21:05 | TRUMPUSDT | LONG | TP_clean | осторожно 61% |
| 2360 | 07.12 | 19:02 | SOPHUSDT | LONG | SL_clean | осторожно 69% |
| 2359 | 07.12 | 14:03 | THEUSDT | LONG | SL_clean | осторожно 65% |
| 2358 | 07.12 | 14:02 | AZTECUSDT | LONG | SL_clean | входить 83% |
| 2357 | 07.12 | 13:07 | WLDUSDT | LONG | SL_clean | осторожно 61% |
| 2356 | 07.12 | 12:10 | SKHYNIXUSDT | SHORT | TP_clean | осторожно 70% |
| 2355 | 07.12 | 08:01 | ZHIPUUSDT | SHORT | SL_clean | осторожно 63% |
| 2354 | 07.12 | 07:39 | TQQQUSDT | SHORT | TP_clean | осторожно 62% |
| 2353 | 07.12 | 07:33 | SAMSUNGUSDT | SHORT | TP_clean | осторожно 62% |
| 2352 | 07.12 | 07:03 | FIGHTUSDT | SHORT | TP_clean | осторожно 64% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-11 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-10 12:30 UTC
- mmscan-snapshot: next run 2026-12-10 18:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
