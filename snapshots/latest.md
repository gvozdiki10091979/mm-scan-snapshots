# MM Scan Shadow Snapshot
Generated: 2026-12-02T06:00:01Z

## Listener Health
- systemd status: **active**
- MainPID: 3053496
- Uptime: 209.0h (active since Mon 2026-11-23 12:58:26 UTC)
- Last signal: 2026-12-02T04:35:20+0000 (#2268 KORUUSDT LONG, ongoing)
- Auto-restarts (since unit start): 12

## Health 24h (window: 2026-12-01T06:00:01Z → 2026-12-02T06:00:01Z)
- New signals: 11 (LONG 7 / SHORT 4)
- Closed: 0 (TP 0, SL 0, SL→rev 0, Sideways 0, N/A 0)
- Ongoing: 11
- TP rate 24h: n/a (<6 closed)
- Listener uptime: 209.0h, restarts: 12
- Last closer: 2026-12-02T03:00:59Z
- Last backfill: 2026-12-02T05:30:02Z
- Anomalies: listener рестартов: 12; ongoing >24h без закрытия: 1

## Health 7d (window: 2026-11-25T06:00:01Z → 2026-12-02T06:00:01Z)
- New signals: 100 (~14.3/day)
- Closed: 88 (TP 58, SL 21, SL→rev 0, Sideways 9, N/A 0)
- Ongoing: 12
- TP rate 7d: 73.4%
- Listener uptime 7d: 100.0% (continuous since unit start)

## Shadow Journal Live
- Total signals: 2268
- Closed: 2256 (TP_clean 1172, SL_clean 781, SL→reverse 0, Sideways 303, N/A 0)
- Ongoing (<24h): 12
- TP rate: 60.0% decided (TP/(TP+SL)) · 52.0% pointwise (excl N/A)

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
| 2268 | 02.12 | 07:35 | KORUUSDT | LONG | ongoing | осторожно 62% |
| 2267 | 02.12 | 06:32 | CSOPSKHYNIX2LUSDT | LONG | ongoing | осторожно 61% |
| 2266 | 02.12 | 03:32 | SKDDUSDT | SHORT | ongoing | осторожно 63% |
| 2265 | 02.12 | 01:36 | REUSDT | LONG | ongoing | осторожно 67% |
| 2264 | 01.12 | 23:10 | EULUSDT | LONG | ongoing | осторожно 75% |
| 2263 | 01.12 | 20:11 | HBARUSDT | SHORT | ongoing | осторожно 60% |
| 2262 | 01.12 | 19:37 | ARIAUSDT | SHORT | ongoing | осторожно 64% |
| 2261 | 01.12 | 14:08 | REZUSDT | LONG | ongoing | осторожно 68% |
| 2260 | 01.12 | 13:31 | PORTALUSDT | SHORT | ongoing | осторожно 83% |
| 2259 | 01.12 | 09:33 | MVLLUSDT | LONG | ongoing | осторожно 61% |
| 2258 | 01.12 | 09:05 | YBUSDT | LONG | ongoing | осторожно 71% |
| 2257 | 01.12 | 06:04 | BIGTIMEUSDT | SHORT | ongoing | осторожно 74% |
| 2256 | 01.12 | 05:31 | GASUSDT | LONG | TP_clean | осторожно 61% |
| 2255 | 01.12 | 02:07 | ENSOUSDT | LONG | TP_clean | осторожно 61% |
| 2254 | 01.12 | 01:06 | LITUSDT | LONG | TP_clean | осторожно 61% |
| 2253 | 01.12 | 00:37 | CXMTUSDT | LONG | TP_clean | осторожно 65% |
| 2252 | 01.12 | 00:07 | 1000PEPEUSDT | LONG | TP_clean | осторожно 60% |
| 2251 | 30.11 | 23:39 | CSOPSKHYNIX2LUSDT | LONG | TP_clean | осторожно 63% |
| 2250 | 30.11 | 23:04 | AXTIUSDT | LONG | TP_clean | осторожно 64% |
| 2249 | 30.11 | 23:01 | RIVERUSDT | LONG | TP_clean | осторожно 61% |
| 2248 | 30.11 | 19:02 | QTUMUSDT | LONG | TP_clean | осторожно 61% |
| 2247 | 30.11 | 18:31 | BLURUSDT | SHORT | TP_clean | осторожно 78% |
| 2246 | 30.11 | 18:30 | VANAUSDT | LONG | TP_clean | осторожно 61% |
| 2245 | 30.11 | 17:32 | ENSOUSDT | LONG | TP_clean | осторожно 61% |
| 2244 | 30.11 | 16:38 | OUSDT | SHORT | TP_clean | входить 90% |
| 2243 | 30.11 | 16:36 | GRVTUSDT | SHORT | TP_clean | осторожно 79% |
| 2242 | 30.11 | 12:32 | CSOPSKHYNIX2LUSDT | LONG | TP_clean | осторожно 61% |
| 2241 | 30.11 | 12:31 | REUSDT | LONG | TP_clean | осторожно 61% |
| 2240 | 30.11 | 11:31 | ZHIPUUSDT | SHORT | SL_clean | осторожно 66% |
| 2239 | 30.11 | 11:31 | THEUSDT | LONG | SL_clean | осторожно 62% |
| 2238 | 30.11 | 10:04 | CYBERUSDT | LONG | Sideways | осторожно 60% |
| 2237 | 30.11 | 07:33 | GRVTUSDT | SHORT | TP_clean | осторожно 69% |
| 2236 | 30.11 | 07:30 | YBUSDT | LONG | TP_clean | осторожно 70% |
| 2235 | 30.11 | 07:07 | SENTUSDT | SHORT | TP_clean | осторожно 71% |
| 2234 | 30.11 | 04:03 | SKDDUSDT | SHORT | SL_clean | осторожно 67% |
| 2233 | 30.11 | 04:02 | THEUSDT | LONG | TP_clean | осторожно 70% |
| 2232 | 30.11 | 03:33 | MONUSDT | SHORT | TP_clean | осторожно 60% |
| 2231 | 30.11 | 01:31 | BLURUSDT | SHORT | TP_clean | осторожно 64% |
| 2230 | 29.11 | 13:02 | WLFIUSDT | SHORT | TP_clean | осторожно 62% |
| 2229 | 29.11 | 05:02 | TLMUSDT | LONG | SL_clean | осторожно 69% |
| 2228 | 28.11 | 23:30 | WCTUSDT | LONG | TP_clean | осторожно 68% |
| 2227 | 28.11 | 23:09 | ETHFIUSDT | SHORT | TP_clean | осторожно 67% |
| 2226 | 28.11 | 22:31 | EVAAUSDT | SHORT | SL_clean | осторожно 61% |
| 2225 | 28.11 | 19:34 | NEARUSDT | SHORT | TP_clean | осторожно 82% |
| 2224 | 28.11 | 19:03 | BLURUSDT | SHORT | TP_clean | входить 81% |
| 2223 | 28.11 | 17:04 | NBISUSDT | SHORT | SL_clean | осторожно 72% |
| 2222 | 28.11 | 16:34 | ARBUSDT | SHORT | TP_clean | осторожно 72% |
| 2221 | 28.11 | 16:10 | HOODUSDT | SHORT | Sideways | осторожно 79% |
| 2220 | 28.11 | 15:04 | HAEDALUSDT | LONG | TP_clean | осторожно 61% |
| 2219 | 28.11 | 14:39 | INITUSDT | SHORT | SL_clean | осторожно 61% |

## Cron jobs
- mmscan-daily-closer: next run 2026-12-03 03:00 UTC
- mmscan-hourly-backfill: next run 2026-12-02 06:30 UTC
- mmscan-snapshot: next run 2026-12-02 12:00 UTC

## Pending items (для PM)
- 4 REAL FLAG: ETHFI #132, TIA #137, POL #271, KERNEL #361
- 19 NOT_FOUND_IN_v17_13 (lessons learned)
- File-lock на shadow_journal saves (Phase 3b, отложено)

_v17_13 frozen; shadow lineage: live с 09.06 + 12.05–09.06 через FULL backfill_
