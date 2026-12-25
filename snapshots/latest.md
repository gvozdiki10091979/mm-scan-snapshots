# MM Scan Shadow Snapshot
Generated: 2026-12-25T18:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 773.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-25T15:06:09+0000 (#2573 MINIMAXUSDT SHORT, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-24T18:00:01Z → 2026-12-25T18:00:01Z)
- New signals: 8 (LONG 3 / SHORT 5)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 8
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 773.0h, restarts: 12
- Last closer: 2026-12-25T03:01:04Z
- Last backfill: 2026-12-25T17:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 5

## Health 7d (window: 2026-12-18T18:00:01Z → 2026-12-25T18:00:01Z)
- New signals: 76 (~10.9/day)
- Closed: 63 (TP 34, SL 16, SL→rev 0, Sideways 13, N/A 0)
- Ongoing: 13
- TP rate 7d: 68.0%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2573
- Closed: 2560 (TP_clean 1340, SL_clean 874, SL→reverse 0, Sideways 346, N/A 0)
- Ongoing (<24h): 13
- TP rate: 60.5% decided (TP/(TP+SL)) · 52.3% pointwise (excl N/A)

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
| 2573 | 25.12 | 18:06 | MINIMAXUSDT | SHORT | ongoing | осторожно 62% |
| 2572 | 25.12 | 07:31 | BTWUSDT | SHORT | ongoing | осторожно 62% |
| 2571 | 25.12 | 07:31 | INITUSDT | SHORT | ongoing | осторожно 61% |
| 2570 | 25.12 | 01:30 | USELESSUSDT | LONG | ongoing | осторожно 67% |
| 2569 | 24.12 | 23:34 | NVDLUSDT | LONG | ongoing | осторожно 61% |
| 2568 | 24.12 | 22:05 | NATGASUSDT | SHORT | ongoing | осторожно 63% |
| 2567 | 24.12 | 21:34 | SOXSUSDT | LONG | ongoing | осторожно 62% |
| 2566 | 24.12 | 21:04 | ANDDUSDT | SHORT | ongoing | осторожно 74% |
| 2565 | 24.12 | 20:03 | SOXSUSDT | SHORT | ongoing | осторожно 68% |
| 2564 | 24.12 | 16:02 | ZILUSDT | LONG | ongoing | осторожно 70% |
| 2563 | 24.12 | 13:03 | XMRUSDT | SHORT | ongoing | входить 87% |
| 2562 | 24.12 | 11:31 | OUSDT | SHORT | ongoing | осторожно 62% |
| 2561 | 24.12 | 11:02 | CYBERUSDT | LONG | ongoing | осторожно 61% |
| 2560 | 24.12 | 03:01 | GPROUSDT | LONG | TP_clean | осторожно 61% |
| 2559 | 23.12 | 22:32 | DIAUSDT | LONG | TP_clean | осторожно 65% |
| 2558 | 23.12 | 21:31 | CRMLUSDT | LONG | TP_clean | осторожно 73% |
| 2557 | 23.12 | 21:01 | OUSDT | SHORT | SL_clean | осторожно 71% |
| 2556 | 23.12 | 19:03 | RVNUSDT | LONG | TP_clean | осторожно 67% |
| 2555 | 23.12 | 17:31 | MPUSDT | LONG | TP_clean | осторожно 64% |
| 2554 | 23.12 | 17:31 | CCUSDT | LONG | TP_clean | осторожно 66% |
| 2553 | 23.12 | 16:06 | HYPEUSDT | LONG | TP_clean | осторожно 64% |
| 2552 | 23.12 | 12:08 | STRCUSDT | LONG | Sideways | осторожно 65% |
| 2551 | 23.12 | 10:40 | ZHIPUUSDT | SHORT | SL_clean | осторожно 63% |
| 2550 | 23.12 | 10:36 | CCUSDT | LONG | TP_clean | осторожно 62% |
| 2549 | 23.12 | 10:07 | SOXLUSDT | SHORT | SL_clean | осторожно 75% |
| 2548 | 23.12 | 10:06 | INJUSDT | LONG | Sideways | осторожно 64% |
| 2547 | 23.12 | 08:38 | XRPUSDT | LONG | TP_clean | осторожно 70% |
| 2546 | 23.12 | 08:02 | BEUSDT | SHORT | SL_clean | осторожно 70% |
| 2545 | 23.12 | 06:10 | NATGASUSDT | SHORT | Sideways | осторожно 61% |
| 2544 | 23.12 | 02:37 | MRVLUSDT | SHORT | Sideways | осторожно 71% |
| 2543 | 22.12 | 23:39 | STRCUSDT | LONG | Sideways | осторожно 63% |
| 2542 | 22.12 | 22:41 | LITEUSDT | SHORT | Sideways | осторожно 61% |
| 2541 | 22.12 | 22:31 | BANKUSDT | LONG | TP_clean | осторожно 60% |
| 2540 | 22.12 | 22:04 | ETCUSDT | SHORT | SL_clean | осторожно 62% |
| 2539 | 22.12 | 21:10 | AVGOUSDT | SHORT | Sideways | осторожно 66% |
| 2538 | 22.12 | 20:09 | RIVERUSDT | SHORT | SL_clean | осторожно 62% |
| 2537 | 22.12 | 18:36 | CFGUSDT | LONG | TP_clean | осторожно 63% |
| 2536 | 22.12 | 17:31 | MEMEUSDT | LONG | TP_clean | осторожно 60% |
| 2535 | 22.12 | 17:06 | APTUSDT | SHORT | SL_clean | осторожно 62% |
| 2534 | 22.12 | 16:35 | ZKCUSDT | LONG | TP_clean | осторожно 63% |
| 2533 | 22.12 | 12:39 | SAMSUNGUSDT | LONG | TP_clean | осторожно 66% |
| 2532 | 22.12 | 11:31 | PHAUSDT | LONG | TP_clean | осторожно 71% |
| 2531 | 22.12 | 11:02 | ADAUSDT | SHORT | SL_clean | осторожно 60% |
| 2530 | 22.12 | 08:33 | WLFIUSDT | SHORT | TP_clean | осторожно 63% |
| 2529 | 22.12 | 07:01 | ANUUUSDT | SHORT | TP_clean | осторожно 83% |
| 2528 | 22.12 | 06:10 | BEUSDT | SHORT | TP_clean | осторожно 79% |
| 2527 | 22.12 | 04:38 | XRPUSDT | SHORT | SL_clean | осторожно 76% |
| 2526 | 22.12 | 04:05 | SOLUSDT | SHORT | SL_clean | осторожно 70% |
| 2525 | 21.12 | 20:36 | SOLUSDT | SHORT | Sideways | осторожно 69% |
| 2524 | 21.12 | 14:10 | SOLUSDT | SHORT | Sideways | осторожно 66% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-26 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-25 18:30 UTC
- mmscan-snapshot: next run 2026-12-26 00:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
