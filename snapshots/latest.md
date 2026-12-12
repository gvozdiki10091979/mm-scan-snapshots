# MM Scan Shadow Snapshot
Generated: 2026-12-12T12:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 455.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-12T05:03:32+0000 (#2428 ERAUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-11T12:00:01Z → 2026-12-12T12:00:01Z)
- New signals: 12 (LONG 6 / SHORT 6)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 12
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 455.0h, restarts: 12
- Last closer: 2026-12-12T03:00:18Z
- Last backfill: 2026-12-12T11:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 12

## Health 7d (window: 2026-12-05T12:00:01Z → 2026-12-12T12:00:01Z)
- New signals: 105 (~15.0/day)
- Closed: 81 (TP 42, SL 35, SL→rev 0, Sideways 4, N/A 0)
- Ongoing: 24
- TP rate 7d: 54.5%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2428
- Closed: 2404 (TP_clean 1259, SL_clean 831, SL→reverse 0, Sideways 314, N/A 0)
- Ongoing (<24h): 24
- TP rate: 60.2% decided (TP/(TP+SL)) · 52.4% pointwise (excl N/A)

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
| 2428 | 12.12 | 08:03 | ERAUSDT | LONG | ongoing | осторожно 65% |
| 2427 | 12.12 | 02:04 | WOOUSDT | LONG | ongoing | осторожно 64% |
| 2426 | 12.12 | 01:30 | BTWUSDT | LONG | ongoing | осторожно 66% |
| 2425 | 11.12 | 22:36 | UMAUSDT | LONG | ongoing | осторожно 69% |
| 2424 | 11.12 | 22:34 | MINIMAXUSDT | LONG | ongoing | осторожно 70% |
| 2423 | 11.12 | 22:01 | PONSUSDT | SHORT | ongoing | осторожно 61% |
| 2422 | 11.12 | 21:06 | QNTUSDT | SHORT | ongoing | осторожно 61% |
| 2421 | 11.12 | 20:02 | SNXXUSDT | SHORT | ongoing | осторожно 64% |
| 2420 | 11.12 | 17:33 | CKBUSDT | LONG | ongoing | осторожно 60% |
| 2419 | 11.12 | 17:10 | GOOGLUSDT | SHORT | ongoing | осторожно 71% |
| 2418 | 11.12 | 16:09 | XRPUSDT | SHORT | ongoing | осторожно 64% |
| 2417 | 11.12 | 15:37 | OUSDT | SHORT | ongoing | осторожно 60% |
| 2416 | 11.12 | 14:38 | BREVUSDT | LONG | ongoing | осторожно 66% |
| 2415 | 11.12 | 14:06 | SOLUSDT | SHORT | ongoing | осторожно 71% |
| 2414 | 11.12 | 13:38 | BTCUSDT | SHORT | ongoing | осторожно 65% |
| 2413 | 11.12 | 13:04 | QNTUSDT | SHORT | ongoing | осторожно 60% |
| 2412 | 11.12 | 12:31 | BABYUSDT | LONG | ongoing | входить 85% |
| 2411 | 11.12 | 12:06 | HBARUSDT | SHORT | ongoing | осторожно 65% |
| 2410 | 11.12 | 10:34 | CXMTUSDT | LONG | ongoing | осторожно 69% |
| 2409 | 11.12 | 09:35 | ARBUSDT | SHORT | ongoing | осторожно 71% |
| 2408 | 11.12 | 09:13 | BTCUSDT | SHORT | ongoing | осторожно 61% |
| 2407 | 11.12 | 08:33 | XMRUSDT | LONG | ongoing | осторожно 68% |
| 2406 | 11.12 | 08:05 | CXMTUSDT | SHORT | ongoing | осторожно 60% |
| 2405 | 11.12 | 06:30 | WOOUSDT | LONG | ongoing | осторожно 80% |
| 2404 | 11.12 | 00:01 | INITUSDT | LONG | SL_clean | осторожно 60% |
| 2403 | 10.12 | 20:02 | RKLBUSDT | LONG | SL_clean | осторожно 60% |
| 2402 | 10.12 | 15:05 | FIGHTUSDT | LONG | TP_clean | осторожно 66% |
| 2401 | 10.12 | 14:41 | MARSCOINUSDT | SHORT | TP_clean | осторожно 78% |
| 2400 | 10.12 | 09:31 | CKBUSDT | SHORT | TP_clean | осторожно 61% |
| 2399 | 10.12 | 07:08 | BTCUSDT | SHORT | TP_clean | осторожно 72% |
| 2398 | 10.12 | 06:06 | SKHYUSDT | LONG | SL_clean | осторожно 61% |
| 2397 | 10.12 | 05:36 | CXMTUSDT | LONG | TP_clean | осторожно 63% |
| 2396 | 10.12 | 04:33 | KORUUSDT | LONG | TP_clean | осторожно 61% |
| 2395 | 10.12 | 04:31 | SOXLUSDT | SHORT | TP_clean | осторожно 66% |
| 2394 | 10.12 | 04:04 | TSMUSDT | LONG | SL_clean | осторожно 64% |
| 2393 | 10.12 | 03:37 | ETHUSDT | LONG | SL_clean | осторожно 60% |
| 2392 | 10.12 | 02:04 | MUUUSDT | LONG | SL_clean | осторожно 65% |
| 2391 | 10.12 | 01:32 | ALGOUSDT | SHORT | TP_clean | осторожно 65% |
| 2390 | 09.12 | 23:05 | PORTALUSDT | LONG | TP_clean | осторожно 69% |
| 2389 | 09.12 | 20:42 | NETUSDT | LONG | SL_clean | осторожно 60% |
| 2388 | 09.12 | 18:33 | CKBUSDT | SHORT | TP_clean | осторожно 61% |
| 2387 | 09.12 | 17:02 | WETUSDT | LONG | SL_clean | осторожно 68% |
| 2386 | 09.12 | 16:34 | TREEUSDT | LONG | TP_clean | осторожно 60% |
| 2385 | 09.12 | 15:04 | CBRSUSDT | SHORT | SL_clean | осторожно 63% |
| 2384 | 09.12 | 12:35 | ZHONGJIUSDT | SHORT | SL_clean | осторожно 62% |
| 2383 | 09.12 | 12:04 | PORTALUSDT | LONG | TP_clean | осторожно 67% |
| 2382 | 09.12 | 09:35 | WDCUSDT | SHORT | SL_clean | осторожно 70% |
| 2381 | 09.12 | 05:06 | ATOMUSDT | SHORT | Sideways | осторожно 62% |
| 2380 | 09.12 | 02:38 | MEMEUSDT | SHORT | SL_clean | осторожно 62% |
| 2379 | 09.12 | 02:08 | WDCUSDT | SHORT | SL_clean | осторожно 62% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-13 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-12 12:30 UTC
- mmscan-snapshot: next run 2026-12-12 18:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
