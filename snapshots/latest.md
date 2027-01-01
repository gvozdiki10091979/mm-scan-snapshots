# MM Scan Shadow Snapshot
Generated: 2027-01-01T12:00:02Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 935.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2027-01-01T11:34:18+0000 (#2650 INJUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-31T12:00:02Z → 2027-01-01T12:00:02Z)
- New signals: 21 (LONG 7 / SHORT 14)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 21
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 935.0h, restarts: 12
- Last closer: 2027-01-01T03:01:14Z
- Last backfill: 2027-01-01T11:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 3

## Health 7d (window: 2026-12-25T12:00:02Z → 2027-01-01T12:00:02Z)
- New signals: 78 (~11.1/day)
- Closed: 54 (TP 16, SL 25, SL→rev 0, Sideways 13, N/A 0)
- Ongoing: 24
- TP rate 7d: 39.0%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2650
- Closed: 2626 (TP_clean 1358, SL_clean 904, SL→reverse 0, Sideways 364, N/A 0)
- Ongoing (<24h): 24
- TP rate: 60.0% decided (TP/(TP+SL)) · 51.7% pointwise (excl N/A)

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
| 2650 | 01.01 | 14:34 | INJUSDT | LONG | ongoing | осторожно 61% |
| 2649 | 01.01 | 12:11 | LITEUSDT | SHORT | ongoing | осторожно 70% |
| 2648 | 01.01 | 12:06 | SOLUSDT | LONG | ongoing | осторожно 62% |
| 2647 | 01.01 | 12:04 | ZENUSDT | LONG | ongoing | осторожно 61% |
| 2646 | 01.01 | 10:03 | MONUSDT | SHORT | ongoing | осторожно 71% |
| 2645 | 01.01 | 09:03 | MINAUSDT | LONG | ongoing | осторожно 61% |
| 2644 | 01.01 | 08:06 | QNTUSDT | SHORT | ongoing | осторожно 71% |
| 2643 | 01.01 | 07:11 | BTCUSDT | SHORT | ongoing | осторожно 74% |
| 2642 | 01.01 | 07:08 | LINKUSDT | SHORT | ongoing | осторожно 64% |
| 2641 | 01.01 | 06:09 | AAVEUSDT | SHORT | ongoing | осторожно 66% |
| 2640 | 01.01 | 06:07 | CRWVUSDT | SHORT | ongoing | осторожно 60% |
| 2639 | 01.01 | 05:05 | PANWUSDT | SHORT | ongoing | осторожно 64% |
| 2638 | 01.01 | 04:06 | BCHUSDT | SHORT | ongoing | осторожно 64% |
| 2637 | 01.01 | 02:33 | ARBUSDT | SHORT | ongoing | осторожно 60% |
| 2636 | 01.01 | 02:11 | LITEUSDT | SHORT | ongoing | осторожно 62% |
| 2635 | 01.01 | 02:10 | NBISUSDT | SHORT | ongoing | осторожно 61% |
| 2634 | 01.01 | 02:09 | BNBUSDT | SHORT | ongoing | осторожно 66% |
| 2633 | 01.01 | 02:02 | REDUSDT | LONG | ongoing | осторожно 60% |
| 2632 | 31.12 | 18:01 | ACUUSDT | LONG | ongoing | осторожно 67% |
| 2631 | 31.12 | 16:03 | SANDUSDT | LONG | ongoing | осторожно 61% |
| 2630 | 31.12 | 15:09 | ORCLUSDT | SHORT | ongoing | осторожно 62% |
| 2629 | 31.12 | 14:39 | AVGOUSDT | SHORT | ongoing | осторожно 67% |
| 2628 | 31.12 | 11:02 | ZKPUSDT | LONG | ongoing | осторожно 67% |
| 2627 | 31.12 | 10:38 | AIOUSDT | LONG | ongoing | осторожно 75% |
| 2626 | 31.12 | 03:38 | LITUSDT | SHORT | SL_clean | осторожно 77% |
| 2625 | 31.12 | 02:06 | SKHYUSDT | SHORT | Sideways | осторожно 68% |
| 2624 | 30.12 | 23:38 | FIGHTUSDT | SHORT | TP_clean | осторожно 66% |
| 2623 | 30.12 | 22:37 | KORUUSDT | SHORT | TP_clean | осторожно 63% |
| 2622 | 30.12 | 21:01 | AAVEUSDT | SHORT | SL_clean | осторожно 65% |
| 2621 | 30.12 | 20:05 | AEROUSDT | SHORT | SL_clean | осторожно 62% |
| 2620 | 30.12 | 20:02 | BMNRUSDT | SHORT | SL_clean | осторожно 62% |
| 2619 | 30.12 | 18:35 | CYPHUSDT | LONG | TP_clean | осторожно 69% |
| 2618 | 30.12 | 15:05 | SKHYUSDT | LONG | Sideways | осторожно 62% |
| 2617 | 30.12 | 14:04 | HYPEUSDT | SHORT | SL_clean | осторожно 74% |
| 2616 | 30.12 | 11:31 | PIEVERSEUSDT | LONG | SL_clean | осторожно 65% |
| 2615 | 30.12 | 11:30 | YBUSDT | LONG | SL_clean | осторожно 68% |
| 2614 | 30.12 | 11:06 | SOXSUSDT | SHORT | SL_clean | осторожно 67% |
| 2613 | 30.12 | 08:33 | AAOIUSDT | LONG | SL_clean | осторожно 64% |
| 2612 | 30.12 | 07:37 | ZHONGJIUSDT | SHORT | Sideways | осторожно 65% |
| 2611 | 30.12 | 07:32 | CATIUSDT | SHORT | TP_clean | осторожно 70% |
| 2610 | 30.12 | 07:09 | LITEUSDT | SHORT | Sideways | осторожно 67% |
| 2609 | 30.12 | 07:05 | BMNRUSDT | SHORT | SL_clean | осторожно 62% |
| 2608 | 30.12 | 05:07 | VVVUSDT | LONG | SL_clean | осторожно 61% |
| 2607 | 30.12 | 02:34 | DIAUSDT | LONG | TP_clean | осторожно 67% |
| 2606 | 30.12 | 02:08 | BEUSDT | SHORT | SL_clean | осторожно 62% |
| 2605 | 29.12 | 23:06 | VVVUSDT | LONG | SL_clean | осторожно 62% |
| 2604 | 29.12 | 21:37 | ICPUSDT | SHORT | Sideways | осторожно 66% |
| 2603 | 29.12 | 21:36 | ZHIPUUSDT | SHORT | TP_clean | осторожно 65% |
| 2602 | 29.12 | 21:35 | IRENUSDT | SHORT | TP_clean | осторожно 70% |
| 2601 | 29.12 | 19:05 | SAHARAUSDT | SHORT | TP_clean | осторожно 71% |

## Cron jobs
- mmscan-daily-closer: next run 2027-01-02 03:00 UTC
- mmscan-hourly-backfill: next run 2027-01-01 12:30 UTC
- mmscan-snapshot: next run 2027-01-01 18:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
