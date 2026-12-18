# MM Scan Shadow Snapshot
Generated: 2026-12-18T12:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 599.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-18T07:03:03+0000 (#2496 BANKUSDT SHORT, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-17T12:00:01Z → 2026-12-18T12:00:01Z)
- New signals: 8 (LONG 4 / SHORT 4)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 8
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 599.0h, restarts: 12
- Last closer: 2026-12-18T03:00:47Z
- Last backfill: 2026-12-18T11:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 3

## Health 7d (window: 2026-12-11T12:00:01Z → 2026-12-18T12:00:01Z)
- New signals: 80 (~11.4/day)
- Closed: 69 (TP 37, SL 21, SL→rev 0, Sideways 11, N/A 0)
- Ongoing: 11
- TP rate 7d: 63.8%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2496
- Closed: 2485 (TP_clean 1298, SL_clean 856, SL→reverse 0, Sideways 331, N/A 0)
- Ongoing (<24h): 11
- TP rate: 60.3% decided (TP/(TP+SL)) · 52.2% pointwise (excl N/A)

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
| 2496 | 18.12 | 10:03 | BANKUSDT | SHORT | ongoing | входить 90% |
| 2495 | 18.12 | 06:04 | POPMARTUSDT | LONG | ongoing | осторожно 65% |
| 2494 | 18.12 | 05:01 | BANKUSDT | LONG | ongoing | осторожно 66% |
| 2493 | 18.12 | 04:31 | BANKUSDT | SHORT | ongoing | входить 88% |
| 2492 | 17.12 | 23:02 | HYPEUSDT | SHORT | ongoing | осторожно 74% |
| 2491 | 17.12 | 19:33 | LUMIAUSDT | SHORT | ongoing | осторожно 73% |
| 2490 | 17.12 | 19:01 | EGLDUSDT | LONG | ongoing | осторожно 61% |
| 2489 | 17.12 | 15:01 | BTWUSDT | LONG | ongoing | осторожно 70% |
| 2488 | 17.12 | 13:31 | LSKUSDT | LONG | ongoing | осторожно 69% |
| 2487 | 17.12 | 07:00 | NOTUSDT | LONG | ongoing | осторожно 65% |
| 2486 | 17.12 | 06:31 | LUMIAUSDT | SHORT | ongoing | осторожно 62% |
| 2485 | 17.12 | 04:31 | BANKUSDT | LONG | TP_clean | осторожно 64% |
| 2484 | 17.12 | 02:37 | SPCXUSDT | SHORT | Sideways | осторожно 62% |
| 2483 | 17.12 | 02:04 | BRUSDT | SHORT | SL_clean | осторожно 63% |
| 2482 | 17.12 | 01:32 | KAIAUSDT | LONG | Sideways | осторожно 64% |
| 2481 | 17.12 | 00:01 | MEMEUSDT | SHORT | SL_clean | входить 82% |
| 2480 | 16.12 | 23:00 | ATOMUSDT | LONG | TP_clean | осторожно 62% |
| 2479 | 16.12 | 22:02 | APEUSDT | LONG | TP_clean | осторожно 67% |
| 2478 | 16.12 | 16:10 | OUSDT | LONG | TP_clean | осторожно 70% |
| 2477 | 16.12 | 16:08 | KAIAUSDT | LONG | SL_clean | осторожно 63% |
| 2476 | 16.12 | 13:05 | SQQQUSDT | LONG | SL_clean | осторожно 64% |
| 2475 | 16.12 | 11:31 | ARKUSDT | LONG | TP_clean | осторожно 61% |
| 2474 | 16.12 | 09:11 | UNITREEUSDT | LONG | TP_clean | осторожно 73% |
| 2473 | 16.12 | 09:04 | ICPUSDT | SHORT | TP_clean | осторожно 63% |
| 2472 | 16.12 | 04:34 | ANTUSDT | LONG | TP_clean | осторожно 65% |
| 2471 | 16.12 | 02:38 | 1000PEPEUSDT | SHORT | SL_clean | осторожно 64% |
| 2470 | 16.12 | 02:05 | SKHYUSDT | SHORT | SL_clean | осторожно 62% |
| 2469 | 16.12 | 02:02 | SKHYNIXUSDT | SHORT | SL_clean | осторожно 74% |
| 2468 | 15.12 | 22:37 | IOTXUSDT | SHORT | TP_clean | входить 87% |
| 2467 | 15.12 | 22:09 | BIGTIMEUSDT | LONG | TP_clean | осторожно 67% |
| 2466 | 15.12 | 21:38 | XPLUSDT | SHORT | TP_clean | осторожно 74% |
| 2465 | 15.12 | 21:37 | OPGUSDT | LONG | TP_clean | осторожно 63% |
| 2464 | 15.12 | 20:39 | GRAMUSDT | SHORT | TP_clean | осторожно 73% |
| 2463 | 15.12 | 20:31 | LSKUSDT | LONG | SL_clean | осторожно 62% |
| 2462 | 15.12 | 20:10 | AVAXUSDT | SHORT | Sideways | осторожно 66% |
| 2461 | 15.12 | 18:35 | ADAUSDT | SHORT | Sideways | осторожно 62% |
| 2460 | 15.12 | 18:33 | RENDERUSDT | SHORT | Sideways | осторожно 65% |
| 2459 | 15.12 | 18:12 | DASHUSDT | SHORT | TP_clean | осторожно 72% |
| 2458 | 15.12 | 18:11 | EIGENUSDT | SHORT | TP_clean | осторожно 66% |
| 2457 | 15.12 | 18:05 | 1000BONKUSDT | SHORT | Sideways | осторожно 69% |
| 2456 | 15.12 | 14:32 | MIRAUSDT | LONG | SL_clean | осторожно 60% |
| 2455 | 15.12 | 13:36 | SAMSUNGUSDT | SHORT | TP_clean | осторожно 74% |
| 2454 | 15.12 | 13:34 | MRVLUSDT | LONG | TP_clean | осторожно 60% |
| 2453 | 15.12 | 09:09 | QCOMUSDT | SHORT | TP_clean | осторожно 62% |
| 2452 | 15.12 | 09:06 | LAUSDT | LONG | TP_clean | осторожно 63% |
| 2451 | 15.12 | 06:32 | ARBUSDT | SHORT | SL_clean | осторожно 64% |
| 2450 | 15.12 | 04:37 | HYPEUSDT | SHORT | SL_clean | осторожно 65% |
| 2449 | 15.12 | 01:02 | KAIAUSDT | LONG | TP_clean | осторожно 64% |
| 2448 | 14.12 | 20:39 | AXLUSDT | LONG | TP_clean | осторожно 67% |
| 2447 | 14.12 | 18:32 | PREDICTUSDT | SHORT | TP_clean | осторожно 60% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-19 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-18 12:30 UTC
- mmscan-snapshot: next run 2026-12-18 18:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
