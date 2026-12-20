# MM Scan Shadow Snapshot
Generated: 2026-12-20T18:00:02Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 653.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-20T11:32:50+0000 (#2512 NOTUSDT SHORT, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-19T18:00:02Z → 2026-12-20T18:00:02Z)
- New signals: 6 (LONG 2 / SHORT 4)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 6
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 653.0h, restarts: 12
- Last closer: 2026-12-20T03:00:28Z
- Last backfill: 2026-12-20T17:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 3

## Health 7d (window: 2026-12-13T18:00:02Z → 2026-12-20T18:00:02Z)
- New signals: 71 (~10.1/day)
- Closed: 62 (TP 34, SL 15, SL→rev 0, Sideways 13, N/A 0)
- Ongoing: 9
- TP rate 7d: 69.4%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2512
- Closed: 2503 (TP_clean 1308, SL_clean 858, SL→reverse 0, Sideways 337, N/A 0)
- Ongoing (<24h): 9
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
| 2512 | 20.12 | 14:32 | NOTUSDT | SHORT | ongoing | осторожно 65% |
| 2511 | 20.12 | 11:06 | TRUMPUSDT | SHORT | ongoing | осторожно 62% |
| 2510 | 20.12 | 10:02 | WOOUSDT | SHORT | ongoing | осторожно 62% |
| 2509 | 20.12 | 06:06 | XPLUSDT | LONG | ongoing | осторожно 63% |
| 2508 | 19.12 | 22:32 | AKEUSDT | LONG | ongoing | осторожно 61% |
| 2507 | 19.12 | 21:02 | NOTUSDT | SHORT | ongoing | осторожно 67% |
| 2506 | 19.12 | 19:03 | ALGOUSDT | SHORT | ongoing | осторожно 64% |
| 2505 | 19.12 | 19:01 | OUSDT | SHORT | ongoing | осторожно 73% |
| 2504 | 19.12 | 16:31 | BARDUSDT | LONG | ongoing | осторожно 61% |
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

## Cron jobs
- mmscan-daily-closer: next run 2026-12-21 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-20 18:30 UTC
- mmscan-snapshot: next run 2026-12-21 00:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
