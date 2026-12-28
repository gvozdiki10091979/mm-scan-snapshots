# MM Scan Shadow Snapshot
Generated: 2026-12-28T18:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 845.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-28T17:11:09+0000 (#2592 AXTIUSDT SHORT, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-27T18:00:01Z → 2026-12-28T18:00:01Z)
- New signals: 5 (LONG 2 / SHORT 3)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 5
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 845.0h, restarts: 12
- Last closer: 2026-12-28T03:00:30Z
- Last backfill: 2026-12-28T17:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 1

## Health 7d (window: 2026-12-21T18:00:01Z → 2026-12-28T18:00:01Z)
- New signals: 67 (~9.6/day)
- Closed: 61 (TP 23, SL 20, SL→rev 0, Sideways 18, N/A 0)
- Ongoing: 6
- TP rate 7d: 53.5%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2592
- Closed: 2586 (TP_clean 1345, SL_clean 884, SL→reverse 0, Sideways 357, N/A 0)
- Ongoing (<24h): 6
- TP rate: 60.3% decided (TP/(TP+SL)) · 52.0% pointwise (excl N/A)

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
| 2592 | 28.12 | 20:11 | AXTIUSDT | SHORT | ongoing | осторожно 64% |
| 2591 | 28.12 | 18:09 | ALGOUSDT | SHORT | ongoing | осторожно 63% |
| 2590 | 28.12 | 11:03 | UNITREEUSDT | LONG | ongoing | осторожно 65% |
| 2589 | 28.12 | 06:07 | BIOUSDT | SHORT | ongoing | осторожно 62% |
| 2588 | 28.12 | 02:33 | MAGMAUSDT | LONG | ongoing | осторожно 63% |
| 2587 | 27.12 | 16:31 | MIRAUSDT | LONG | ongoing | осторожно 67% |
| 2586 | 27.12 | 00:32 | GALAUSDT | SHORT | Sideways | осторожно 68% |
| 2585 | 27.12 | 00:04 | XMRUSDT | SHORT | Sideways | осторожно 68% |
| 2584 | 26.12 | 20:04 | ATUSDT | LONG | TP_clean | осторожно 66% |
| 2583 | 26.12 | 15:00 | SAHARAUSDT | LONG | TP_clean | осторожно 84% |
| 2582 | 26.12 | 14:03 | TUSDT | LONG | SL_clean | осторожно 60% |
| 2581 | 26.12 | 14:00 | AIGENSYNUSDT | LONG | SL_clean | осторожно 61% |
| 2580 | 26.12 | 13:39 | NOTUSDT | LONG | Sideways | осторожно 69% |
| 2579 | 26.12 | 12:01 | MEUSDT | LONG | SL_clean | осторожно 65% |
| 2578 | 26.12 | 11:01 | ZKCUSDT | LONG | SL_clean | осторожно 74% |
| 2577 | 26.12 | 05:01 | ATUSDT | LONG | SL_clean | осторожно 61% |
| 2576 | 26.12 | 03:10 | MINIMAXUSDT | SHORT | Sideways | осторожно 62% |
| 2575 | 26.12 | 00:33 | BATUSDT | LONG | TP_clean | осторожно 74% |
| 2574 | 25.12 | 21:11 | ALGOUSDT | SHORT | Sideways | осторожно 64% |
| 2573 | 25.12 | 18:06 | MINIMAXUSDT | SHORT | Sideways | осторожно 62% |
| 2572 | 25.12 | 07:31 | BTWUSDT | SHORT | SL_clean | осторожно 62% |
| 2571 | 25.12 | 07:31 | INITUSDT | SHORT | SL_clean | осторожно 61% |
| 2570 | 25.12 | 01:30 | USELESSUSDT | LONG | TP_clean | осторожно 67% |
| 2569 | 24.12 | 23:34 | NVDLUSDT | LONG | Sideways | осторожно 61% |
| 2568 | 24.12 | 22:05 | NATGASUSDT | SHORT | Sideways | осторожно 63% |
| 2567 | 24.12 | 21:34 | SOXSUSDT | LONG | Sideways | осторожно 62% |
| 2566 | 24.12 | 21:04 | ANDDUSDT | SHORT | Sideways | осторожно 74% |
| 2565 | 24.12 | 20:03 | SOXSUSDT | SHORT | SL_clean | осторожно 68% |
| 2564 | 24.12 | 16:02 | ZILUSDT | LONG | TP_clean | осторожно 70% |
| 2563 | 24.12 | 13:03 | XMRUSDT | SHORT | SL_clean | входить 87% |
| 2562 | 24.12 | 11:31 | OUSDT | SHORT | SL_clean | осторожно 62% |
| 2561 | 24.12 | 11:02 | CYBERUSDT | LONG | Sideways | осторожно 61% |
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

## Cron jobs
- mmscan-daily-closer: next run 2026-12-29 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-28 18:30 UTC
- mmscan-snapshot: next run 2026-12-29 00:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
