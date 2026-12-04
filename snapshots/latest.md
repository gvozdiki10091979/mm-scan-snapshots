# MM Scan Shadow Snapshot
Generated: 2026-12-04T06:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 257.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-04T05:02:14+0000 (#2299 SAHARAUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-03T06:00:01Z → 2026-12-04T06:00:01Z)
- New signals: 18 (LONG 4 / SHORT 14)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 18
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 257.0h, restarts: 12
- Last closer: 2026-12-04T03:00:41Z
- Last backfill: 2026-12-04T05:30:02Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 2

## Health 7d (window: 2026-11-27T06:00:01Z → 2026-12-04T06:00:01Z)
- New signals: 101 (~14.4/day)
- Closed: 81 (TP 59, SL 16, SL→rev 0, Sideways 6, N/A 0)
- Ongoing: 20
- TP rate 7d: 78.7%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2299
- Closed: 2279 (TP_clean 1190, SL_clean 786, SL→reverse 0, Sideways 303, N/A 0)
- Ongoing (<24h): 20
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
| 2299 | 04.12 | 08:02 | SAHARAUSDT | LONG | ongoing | осторожно 68% |
| 2298 | 04.12 | 07:08 | BNBUSDT | SHORT | ongoing | осторожно 88% |
| 2297 | 04.12 | 06:01 | SKUUUSDT | LONG | ongoing | осторожно 65% |
| 2296 | 04.12 | 05:40 | AXSUSDT | SHORT | ongoing | осторожно 74% |
| 2295 | 04.12 | 05:39 | ETCUSDT | SHORT | ongoing | осторожно 60% |
| 2294 | 04.12 | 03:05 | LDOUSDT | SHORT | ongoing | осторожно 65% |
| 2293 | 04.12 | 03:04 | BLESSUSDT | SHORT | ongoing | входить 85% |
| 2292 | 04.12 | 02:01 | SKDDUSDT | SHORT | ongoing | осторожно 63% |
| 2291 | 04.12 | 00:40 | LITUSDT | SHORT | ongoing | осторожно 70% |
| 2290 | 04.12 | 00:06 | CLUSDT | SHORT | ongoing | осторожно 60% |
| 2289 | 03.12 | 22:38 | APEUSDT | SHORT | ongoing | входить 90% |
| 2288 | 03.12 | 20:37 | CAKEUSDT | SHORT | ongoing | осторожно 62% |
| 2287 | 03.12 | 20:35 | XRPUSDT | SHORT | ongoing | осторожно 81% |
| 2286 | 03.12 | 20:34 | ETHFIUSDT | LONG | ongoing | осторожно 66% |
| 2285 | 03.12 | 18:39 | DOTUSDT | SHORT | ongoing | осторожно 71% |
| 2284 | 03.12 | 18:31 | PNUTUSDT | LONG | ongoing | осторожно 60% |
| 2283 | 03.12 | 17:34 | ATUSDT | SHORT | ongoing | входить 80% |
| 2282 | 03.12 | 11:34 | DOTUSDT | SHORT | ongoing | осторожно 76% |
| 2281 | 03.12 | 08:33 | VANAUSDT | SHORT | ongoing | осторожно 67% |
| 2280 | 03.12 | 07:09 | 1000BONKUSDT | LONG | ongoing | осторожно 63% |
| 2279 | 03.12 | 05:36 | ETCUSDT | SHORT | TP_clean | осторожно 62% |
| 2278 | 03.12 | 03:35 | VANAUSDT | LONG | TP_clean | осторожно 78% |
| 2277 | 03.12 | 02:01 | MEMEUSDT | LONG | TP_clean | осторожно 67% |
| 2276 | 03.12 | 01:30 | RIVERUSDT | SHORT | SL_clean | осторожно 62% |
| 2275 | 02.12 | 23:08 | BLUAIUSDT | LONG | TP_clean | осторожно 69% |
| 2274 | 02.12 | 22:01 | SNXXUSDT | LONG | TP_clean | осторожно 61% |
| 2273 | 02.12 | 21:11 | SQQQUSDT | SHORT | SL_clean | осторожно 80% |
| 2272 | 02.12 | 19:30 | SAHARAUSDT | LONG | TP_clean | осторожно 61% |
| 2271 | 02.12 | 15:02 | ANIMEUSDT | LONG | TP_clean | осторожно 62% |
| 2270 | 02.12 | 10:10 | HYPEUSDT | SHORT | TP_clean | осторожно 72% |
| 2269 | 02.12 | 10:09 | TAOUSDT | SHORT | TP_clean | осторожно 63% |
| 2268 | 02.12 | 07:35 | KORUUSDT | LONG | TP_clean | осторожно 62% |
| 2267 | 02.12 | 06:32 | CSOPSKHYNIX2LUSDT | LONG | SL_clean | осторожно 61% |
| 2266 | 02.12 | 03:32 | SKDDUSDT | SHORT | TP_clean | осторожно 63% |
| 2265 | 02.12 | 01:36 | REUSDT | LONG | TP_clean | осторожно 67% |
| 2264 | 01.12 | 23:10 | EULUSDT | LONG | TP_clean | осторожно 75% |
| 2263 | 01.12 | 20:11 | HBARUSDT | SHORT | TP_clean | осторожно 60% |
| 2262 | 01.12 | 19:37 | ARIAUSDT | SHORT | TP_clean | осторожно 64% |
| 2261 | 01.12 | 14:08 | REZUSDT | LONG | TP_clean | осторожно 68% |
| 2260 | 01.12 | 13:31 | PORTALUSDT | SHORT | SL_clean | осторожно 83% |
| 2259 | 01.12 | 09:33 | MVLLUSDT | LONG | TP_clean | осторожно 61% |
| 2258 | 01.12 | 09:05 | YBUSDT | LONG | SL_clean | осторожно 71% |
| 2257 | 01.12 | 06:04 | BIGTIMEUSDT | SHORT | TP_clean | осторожно 74% |
| 2256 | 01.12 | 05:31 | GASUSDT | LONG | TP_clean | осторожно 61% |
| 2255 | 01.12 | 02:07 | ENSOUSDT | LONG | TP_clean | осторожно 61% |
| 2254 | 01.12 | 01:06 | LITUSDT | LONG | TP_clean | осторожно 61% |
| 2253 | 01.12 | 00:37 | CXMTUSDT | LONG | TP_clean | осторожно 65% |
| 2252 | 01.12 | 00:07 | 1000PEPEUSDT | LONG | TP_clean | осторожно 60% |
| 2251 | 30.11 | 23:39 | CSOPSKHYNIX2LUSDT | LONG | TP_clean | осторожно 63% |
| 2250 | 30.11 | 23:04 | AXTIUSDT | LONG | TP_clean | осторожно 64% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-05 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-04 06:30 UTC
- mmscan-snapshot: next run 2026-12-04 12:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
