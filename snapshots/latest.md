# MM Scan Shadow Snapshot
Generated: 2026-12-30T06:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 881.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-30T05:33:23+0000 (#2613 AAOIUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-29T06:00:01Z → 2026-12-30T06:00:01Z)
- New signals: 16 (LONG 6 / SHORT 10)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 16
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 881.0h, restarts: 12
- Last closer: 2026-12-30T03:00:36Z
- Last backfill: 2026-12-30T05:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 1

## Health 7d (window: 2026-12-23T06:00:01Z → 2026-12-30T06:00:01Z)
- New signals: 66 (~9.4/day)
- Closed: 49 (TP 15, SL 19, SL→rev 0, Sideways 15, N/A 0)
- Ongoing: 17
- TP rate 7d: 44.1%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2613
- Closed: 2596 (TP_clean 1347, SL_clean 890, SL→reverse 0, Sideways 359, N/A 0)
- Ongoing (<24h): 17
- TP rate: 60.2% decided (TP/(TP+SL)) · 51.9% pointwise (excl N/A)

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
| 2613 | 30.12 | 08:33 | AAOIUSDT | LONG | ongoing | осторожно 64% |
| 2612 | 30.12 | 07:37 | ZHONGJIUSDT | SHORT | ongoing | осторожно 65% |
| 2611 | 30.12 | 07:32 | CATIUSDT | SHORT | ongoing | осторожно 70% |
| 2610 | 30.12 | 07:09 | LITEUSDT | SHORT | ongoing | осторожно 67% |
| 2609 | 30.12 | 07:05 | BMNRUSDT | SHORT | ongoing | осторожно 62% |
| 2608 | 30.12 | 05:07 | VVVUSDT | LONG | ongoing | осторожно 61% |
| 2607 | 30.12 | 02:34 | DIAUSDT | LONG | ongoing | осторожно 67% |
| 2606 | 30.12 | 02:08 | BEUSDT | SHORT | ongoing | осторожно 62% |
| 2605 | 29.12 | 23:06 | VVVUSDT | LONG | ongoing | осторожно 62% |
| 2604 | 29.12 | 21:37 | ICPUSDT | SHORT | ongoing | осторожно 66% |
| 2603 | 29.12 | 21:36 | ZHIPUUSDT | SHORT | ongoing | осторожно 65% |
| 2602 | 29.12 | 21:35 | IRENUSDT | SHORT | ongoing | осторожно 70% |
| 2601 | 29.12 | 19:05 | SAHARAUSDT | SHORT | ongoing | осторожно 71% |
| 2600 | 29.12 | 18:31 | BARDUSDT | LONG | ongoing | осторожно 67% |
| 2599 | 29.12 | 13:03 | TAOUSDT | SHORT | ongoing | осторожно 69% |
| 2598 | 29.12 | 10:31 | KMNOUSDT | LONG | ongoing | осторожно 61% |
| 2597 | 29.12 | 06:34 | AAOIUSDT | SHORT | ongoing | осторожно 64% |
| 2596 | 29.12 | 05:07 | ZHIPUUSDT | SHORT | SL_clean | осторожно 62% |
| 2595 | 29.12 | 04:35 | IDOLUSDT | SHORT | SL_clean | осторожно 62% |
| 2594 | 28.12 | 22:05 | CCUSDT | SHORT | SL_clean | осторожно 65% |
| 2593 | 28.12 | 22:01 | BELUSDT | LONG | TP_clean | осторожно 68% |
| 2592 | 28.12 | 20:11 | AXTIUSDT | SHORT | Sideways | осторожно 64% |
| 2591 | 28.12 | 18:09 | ALGOUSDT | SHORT | SL_clean | осторожно 63% |
| 2590 | 28.12 | 11:03 | UNITREEUSDT | LONG | Sideways | осторожно 65% |
| 2589 | 28.12 | 06:07 | BIOUSDT | SHORT | TP_clean | осторожно 62% |
| 2588 | 28.12 | 02:33 | MAGMAUSDT | LONG | SL_clean | осторожно 63% |
| 2587 | 27.12 | 16:31 | MIRAUSDT | LONG | SL_clean | осторожно 67% |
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

## Cron jobs
- mmscan-daily-closer: next run 2026-12-31 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-30 06:30 UTC
- mmscan-snapshot: next run 2026-12-30 12:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
