# MM Scan Shadow Snapshot
Generated: 2026-12-13T06:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 473.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-13T05:34:19+0000 (#2440 KAIAUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-12T06:00:01Z → 2026-12-13T06:00:01Z)
- New signals: 12 (LONG 6 / SHORT 6)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 12
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 473.0h, restarts: 12
- Last closer: 2026-12-13T03:01:05Z
- Last backfill: 2026-12-13T05:30:03Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 1

## Health 7d (window: 2026-12-06T06:00:01Z → 2026-12-13T06:00:01Z)
- New signals: 97 (~13.9/day)
- Closed: 84 (TP 36, SL 34, SL→rev 0, Sideways 14, N/A 0)
- Ongoing: 13
- TP rate 7d: 51.4%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2440
- Closed: 2427 (TP_clean 1265, SL_clean 838, SL→reverse 0, Sideways 324, N/A 0)
- Ongoing (<24h): 13
- TP rate: 60.2% decided (TP/(TP+SL)) · 52.1% pointwise (excl N/A)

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
| 2440 | 13.12 | 08:34 | KAIAUSDT | LONG | ongoing | осторожно 61% |
| 2439 | 13.12 | 07:01 | DYMUSDT | LONG | ongoing | осторожно 82% |
| 2438 | 13.12 | 04:34 | 1000000MOGUSDT | SHORT | ongoing | осторожно 67% |
| 2437 | 13.12 | 00:30 | TNSRUSDT | LONG | ongoing | осторожно 67% |
| 2436 | 12.12 | 20:06 | UMAUSDT | SHORT | ongoing | осторожно 60% |
| 2435 | 12.12 | 19:36 | FIGHTUSDT | SHORT | ongoing | осторожно 64% |
| 2434 | 12.12 | 18:10 | STRKUSDT | SHORT | ongoing | осторожно 61% |
| 2433 | 12.12 | 18:08 | BLURUSDT | SHORT | ongoing | осторожно 66% |
| 2432 | 12.12 | 17:04 | PIEVERSEUSDT | LONG | ongoing | осторожно 63% |
| 2431 | 12.12 | 17:01 | PONSUSDT | LONG | ongoing | осторожно 60% |
| 2430 | 12.12 | 15:39 | KITEUSDT | SHORT | ongoing | осторожно 68% |
| 2429 | 12.12 | 15:01 | ATUSDT | LONG | ongoing | осторожно 60% |
| 2428 | 12.12 | 08:03 | ERAUSDT | LONG | ongoing | осторожно 65% |
| 2427 | 12.12 | 02:04 | WOOUSDT | LONG | TP_clean | осторожно 64% |
| 2426 | 12.12 | 01:30 | BTWUSDT | LONG | TP_clean | осторожно 66% |
| 2425 | 11.12 | 22:36 | UMAUSDT | LONG | SL_clean | осторожно 69% |
| 2424 | 11.12 | 22:34 | MINIMAXUSDT | LONG | Sideways | осторожно 70% |
| 2423 | 11.12 | 22:01 | PONSUSDT | SHORT | SL_clean | осторожно 61% |
| 2422 | 11.12 | 21:06 | QNTUSDT | SHORT | TP_clean | осторожно 61% |
| 2421 | 11.12 | 20:02 | SNXXUSDT | SHORT | Sideways | осторожно 64% |
| 2420 | 11.12 | 17:33 | CKBUSDT | LONG | TP_clean | осторожно 60% |
| 2419 | 11.12 | 17:10 | GOOGLUSDT | SHORT | Sideways | осторожно 71% |
| 2418 | 11.12 | 16:09 | XRPUSDT | SHORT | Sideways | осторожно 64% |
| 2417 | 11.12 | 15:37 | OUSDT | SHORT | SL_clean | осторожно 60% |
| 2416 | 11.12 | 14:38 | BREVUSDT | LONG | SL_clean | осторожно 66% |
| 2415 | 11.12 | 14:06 | SOLUSDT | SHORT | Sideways | осторожно 71% |
| 2414 | 11.12 | 13:38 | BTCUSDT | SHORT | Sideways | осторожно 65% |
| 2413 | 11.12 | 13:04 | QNTUSDT | SHORT | Sideways | осторожно 60% |
| 2412 | 11.12 | 12:31 | BABYUSDT | LONG | TP_clean | входить 85% |
| 2411 | 11.12 | 12:06 | HBARUSDT | SHORT | Sideways | осторожно 65% |
| 2410 | 11.12 | 10:34 | CXMTUSDT | LONG | Sideways | осторожно 69% |
| 2409 | 11.12 | 09:35 | ARBUSDT | SHORT | SL_clean | осторожно 71% |
| 2408 | 11.12 | 09:13 | BTCUSDT | SHORT | Sideways | осторожно 61% |
| 2407 | 11.12 | 08:33 | XMRUSDT | LONG | SL_clean | осторожно 68% |
| 2406 | 11.12 | 08:05 | CXMTUSDT | SHORT | TP_clean | осторожно 60% |
| 2405 | 11.12 | 06:30 | WOOUSDT | LONG | SL_clean | осторожно 80% |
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

## Cron jobs
- mmscan-daily-closer: next run 2026-12-14 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-13 06:30 UTC
- mmscan-snapshot: next run 2026-12-13 12:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
