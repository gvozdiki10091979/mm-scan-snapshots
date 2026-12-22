# MM Scan Shadow Snapshot
Generated: 2026-12-22T12:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 695.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-22T09:39:11+0000 (#2533 SAMSUNGUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-21T12:00:01Z → 2026-12-22T12:00:01Z)
- New signals: 9 (LONG 2 / SHORT 7)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 9
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 695.0h, restarts: 12
- Last closer: 2026-12-22T03:00:25Z
- Last backfill: 2026-12-22T11:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 8

## Health 7d (window: 2026-12-15T12:00:01Z → 2026-12-22T12:00:01Z)
- New signals: 77 (~11.0/day)
- Closed: 60 (TP 34, SL 14, SL→rev 0, Sideways 12, N/A 0)
- Ongoing: 17
- TP rate 7d: 70.8%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2533
- Closed: 2516 (TP_clean 1317, SL_clean 862, SL→reverse 0, Sideways 337, N/A 0)
- Ongoing (<24h): 17
- TP rate: 60.4% decided (TP/(TP+SL)) · 52.3% pointwise (excl N/A)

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
| 2533 | 22.12 | 12:39 | SAMSUNGUSDT | LONG | ongoing | осторожно 66% |
| 2532 | 22.12 | 11:31 | PHAUSDT | LONG | ongoing | осторожно 71% |
| 2531 | 22.12 | 11:02 | ADAUSDT | SHORT | ongoing | осторожно 60% |
| 2530 | 22.12 | 08:33 | WLFIUSDT | SHORT | ongoing | осторожно 63% |
| 2529 | 22.12 | 07:01 | ANUUUSDT | SHORT | ongoing | осторожно 83% |
| 2528 | 22.12 | 06:10 | BEUSDT | SHORT | ongoing | осторожно 79% |
| 2527 | 22.12 | 04:38 | XRPUSDT | SHORT | ongoing | осторожно 76% |
| 2526 | 22.12 | 04:05 | SOLUSDT | SHORT | ongoing | осторожно 70% |
| 2525 | 21.12 | 20:36 | SOLUSDT | SHORT | ongoing | осторожно 69% |
| 2524 | 21.12 | 14:10 | SOLUSDT | SHORT | ongoing | осторожно 66% |
| 2523 | 21.12 | 12:37 | EGLDUSDT | LONG | ongoing | осторожно 65% |
| 2522 | 21.12 | 08:36 | SOLUSDT | SHORT | ongoing | осторожно 62% |
| 2521 | 21.12 | 08:31 | RAREUSDT | LONG | ongoing | осторожно 63% |
| 2520 | 21.12 | 08:03 | SOLUSDT | LONG | ongoing | осторожно 63% |
| 2519 | 21.12 | 08:03 | MORPHOUSDT | SHORT | ongoing | осторожно 68% |
| 2518 | 21.12 | 07:05 | SUIUSDT | SHORT | ongoing | осторожно 66% |
| 2517 | 21.12 | 06:01 | OUSDT | SHORT | ongoing | осторожно 63% |
| 2516 | 21.12 | 04:05 | DOTUSDT | SHORT | TP_clean | осторожно 64% |
| 2515 | 21.12 | 02:32 | NOTUSDT | SHORT | TP_clean | осторожно 66% |
| 2514 | 20.12 | 21:10 | FETUSDT | SHORT | TP_clean | осторожно 63% |
| 2513 | 20.12 | 21:05 | MMTUSDT | SHORT | TP_clean | осторожно 61% |
| 2512 | 20.12 | 14:32 | NOTUSDT | SHORT | TP_clean | осторожно 65% |
| 2511 | 20.12 | 11:06 | TRUMPUSDT | SHORT | TP_clean | осторожно 62% |
| 2510 | 20.12 | 10:02 | WOOUSDT | SHORT | TP_clean | осторожно 62% |
| 2509 | 20.12 | 06:06 | XPLUSDT | LONG | SL_clean | осторожно 63% |
| 2508 | 19.12 | 22:32 | AKEUSDT | LONG | SL_clean | осторожно 61% |
| 2507 | 19.12 | 21:02 | NOTUSDT | SHORT | SL_clean | осторожно 67% |
| 2506 | 19.12 | 19:03 | ALGOUSDT | SHORT | SL_clean | осторожно 64% |
| 2505 | 19.12 | 19:01 | OUSDT | SHORT | TP_clean | осторожно 73% |
| 2504 | 19.12 | 16:31 | BARDUSDT | LONG | TP_clean | осторожно 61% |
| 2503 | 19.12 | 05:34 | CLOUSDT | SHORT | TP_clean | осторожно 79% |
| 2502 | 19.12 | 04:04 | ANUUUSDT | LONG | Sideways | осторожно 63% |
| 2501 | 19.12 | 02:35 | SKUUUSDT | LONG | Sideways | осторожно 61% |
| 2500 | 18.12 | 22:37 | EWYUSDT | LONG | Sideways | осторожно 66% |
| 2499 | 18.12 | 22:08 | VVVUSDT | LONG | TP_clean | осторожно 65% |
| 2498 | 18.12 | 22:01 | PANWUSDT | LONG | Sideways | осторожно 63% |
| 2497 | 18.12 | 18:05 | BOTUSDT | LONG | Sideways | осторожно 62% |
| 2496 | 18.12 | 10:03 | BANKUSDT | SHORT | Sideways | входить 90% |
| 2495 | 18.12 | 06:04 | POPMARTUSDT | LONG | SL_clean | осторожно 65% |
| 2494 | 18.12 | 05:01 | BANKUSDT | LONG | TP_clean | осторожно 66% |
| 2493 | 18.12 | 04:31 | BANKUSDT | SHORT | TP_clean | входить 88% |
| 2492 | 17.12 | 23:02 | HYPEUSDT | SHORT | TP_clean | осторожно 74% |
| 2491 | 17.12 | 19:33 | LUMIAUSDT | SHORT | TP_clean | осторожно 73% |
| 2490 | 17.12 | 19:01 | EGLDUSDT | LONG | TP_clean | осторожно 61% |
| 2489 | 17.12 | 15:01 | BTWUSDT | LONG | TP_clean | осторожно 70% |
| 2488 | 17.12 | 13:31 | LSKUSDT | LONG | TP_clean | осторожно 69% |
| 2487 | 17.12 | 07:00 | NOTUSDT | LONG | TP_clean | осторожно 65% |
| 2486 | 17.12 | 06:31 | LUMIAUSDT | SHORT | SL_clean | осторожно 62% |
| 2485 | 17.12 | 04:31 | BANKUSDT | LONG | TP_clean | осторожно 64% |
| 2484 | 17.12 | 02:37 | SPCXUSDT | SHORT | Sideways | осторожно 62% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-23 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-22 12:30 UTC
- mmscan-snapshot: next run 2026-12-22 18:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
