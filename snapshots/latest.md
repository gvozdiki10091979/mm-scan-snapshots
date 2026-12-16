# MM Scan Shadow Snapshot
Generated: 2026-12-16T00:00:02Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 539.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-15T23:38:34+0000 (#2471 1000PEPEUSDT SHORT, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-15T00:00:02Z → 2026-12-16T00:00:02Z)
- New signals: 22 (LONG 6 / SHORT 16)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 22
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 539.0h, restarts: 12
- Last closer: 2026-12-16T00:00:01Z
- Last backfill: 2026-12-16T00:00:01Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 5

## Health 7d (window: 2026-12-09T00:00:02Z → 2026-12-16T00:00:02Z)
- New signals: 91 (~13.0/day)
- Closed: 64 (TP 28, SL 24, SL→rev 0, Sideways 12, N/A 0)
- Ongoing: 27
- TP rate 7d: 53.8%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2471
- Closed: 2444 (TP_clean 1275, SL_clean 844, SL→reverse 0, Sideways 325, N/A 0)
- Ongoing (<24h): 27
- TP rate: 60.2% decided (TP/(TP+SL)) · 52.2% pointwise (excl N/A)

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
| 2471 | 16.12 | 02:38 | 1000PEPEUSDT | SHORT | ongoing | осторожно 64% |
| 2470 | 16.12 | 02:05 | SKHYUSDT | SHORT | ongoing | осторожно 62% |
| 2469 | 16.12 | 02:02 | SKHYNIXUSDT | SHORT | ongoing | осторожно 74% |
| 2468 | 15.12 | 22:37 | IOTXUSDT | SHORT | ongoing | входить 87% |
| 2467 | 15.12 | 22:09 | BIGTIMEUSDT | LONG | ongoing | осторожно 67% |
| 2466 | 15.12 | 21:38 | XPLUSDT | SHORT | ongoing | осторожно 74% |
| 2465 | 15.12 | 21:37 | OPGUSDT | LONG | ongoing | осторожно 63% |
| 2464 | 15.12 | 20:39 | GRAMUSDT | SHORT | ongoing | осторожно 73% |
| 2463 | 15.12 | 20:31 | LSKUSDT | LONG | ongoing | осторожно 62% |
| 2462 | 15.12 | 20:10 | AVAXUSDT | SHORT | ongoing | осторожно 66% |
| 2461 | 15.12 | 18:35 | ADAUSDT | SHORT | ongoing | осторожно 62% |
| 2460 | 15.12 | 18:33 | RENDERUSDT | SHORT | ongoing | осторожно 65% |
| 2459 | 15.12 | 18:12 | DASHUSDT | SHORT | ongoing | осторожно 72% |
| 2458 | 15.12 | 18:11 | EIGENUSDT | SHORT | ongoing | осторожно 66% |
| 2457 | 15.12 | 18:05 | 1000BONKUSDT | SHORT | ongoing | осторожно 69% |
| 2456 | 15.12 | 14:32 | MIRAUSDT | LONG | ongoing | осторожно 60% |
| 2455 | 15.12 | 13:36 | SAMSUNGUSDT | SHORT | ongoing | осторожно 74% |
| 2454 | 15.12 | 13:34 | MRVLUSDT | LONG | ongoing | осторожно 60% |
| 2453 | 15.12 | 09:09 | QCOMUSDT | SHORT | ongoing | осторожно 62% |
| 2452 | 15.12 | 09:06 | LAUSDT | LONG | ongoing | осторожно 63% |
| 2451 | 15.12 | 06:32 | ARBUSDT | SHORT | ongoing | осторожно 64% |
| 2450 | 15.12 | 04:37 | HYPEUSDT | SHORT | ongoing | осторожно 65% |
| 2449 | 15.12 | 01:02 | KAIAUSDT | LONG | ongoing | осторожно 64% |
| 2448 | 14.12 | 20:39 | AXLUSDT | LONG | ongoing | осторожно 67% |
| 2447 | 14.12 | 18:32 | PREDICTUSDT | SHORT | ongoing | осторожно 60% |
| 2446 | 14.12 | 17:04 | EWTUSDT | LONG | ongoing | осторожно 63% |
| 2445 | 14.12 | 12:05 | ZROUSDT | SHORT | ongoing | осторожно 66% |
| 2444 | 14.12 | 04:35 | SOXSUSDT | LONG | TP_clean | осторожно 61% |
| 2443 | 14.12 | 02:03 | IOTXUSDT | LONG | SL_clean | осторожно 71% |
| 2442 | 13.12 | 22:07 | XLMUSDT | LONG | Sideways | осторожно 64% |
| 2441 | 13.12 | 11:03 | UBUSDT | SHORT | TP_clean | осторожно 72% |
| 2440 | 13.12 | 08:34 | KAIAUSDT | LONG | TP_clean | осторожно 61% |
| 2439 | 13.12 | 07:01 | DYMUSDT | LONG | TP_clean | осторожно 82% |
| 2438 | 13.12 | 04:34 | 1000000MOGUSDT | SHORT | SL_clean | осторожно 67% |
| 2437 | 13.12 | 00:30 | TNSRUSDT | LONG | TP_clean | осторожно 67% |
| 2436 | 12.12 | 20:06 | UMAUSDT | SHORT | SL_clean | осторожно 60% |
| 2435 | 12.12 | 19:36 | FIGHTUSDT | SHORT | TP_clean | осторожно 64% |
| 2434 | 12.12 | 18:10 | STRKUSDT | SHORT | TP_clean | осторожно 61% |
| 2433 | 12.12 | 18:08 | BLURUSDT | SHORT | SL_clean | осторожно 66% |
| 2432 | 12.12 | 17:04 | PIEVERSEUSDT | LONG | SL_clean | осторожно 63% |
| 2431 | 12.12 | 17:01 | PONSUSDT | LONG | TP_clean | осторожно 60% |
| 2430 | 12.12 | 15:39 | KITEUSDT | SHORT | TP_clean | осторожно 68% |
| 2429 | 12.12 | 15:01 | ATUSDT | LONG | SL_clean | осторожно 60% |
| 2428 | 12.12 | 08:03 | ERAUSDT | LONG | TP_clean | осторожно 65% |
| 2427 | 12.12 | 02:04 | WOOUSDT | LONG | TP_clean | осторожно 64% |
| 2426 | 12.12 | 01:30 | BTWUSDT | LONG | TP_clean | осторожно 66% |
| 2425 | 11.12 | 22:36 | UMAUSDT | LONG | SL_clean | осторожно 69% |
| 2424 | 11.12 | 22:34 | MINIMAXUSDT | LONG | Sideways | осторожно 70% |
| 2423 | 11.12 | 22:01 | PONSUSDT | SHORT | SL_clean | осторожно 61% |
| 2422 | 11.12 | 21:06 | QNTUSDT | SHORT | TP_clean | осторожно 61% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-16 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-16 00:30 UTC
- mmscan-snapshot: next run 2026-12-16 06:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
