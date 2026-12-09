# Tech debt — Replace lab humidity stand-in with mes-api

**Type:** Tech debt (open)  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-08  
**Logged by:** Elon (draft)  
**Status:** Open — **not** a merge blocker for eng E0  
**Depends on:** MES ticket [`a-mes-docs/.../deferred/01-mes-owns-work-center-humidity-tables-and-read-api.md`](../../../../a-mes-docs/requirements/deferred/01-mes-owns-work-center-humidity-tables-and-read-api.md)  
**Design:** [03-02-line-humidity-log-design.md](../design/03-02-line-humidity-log-design.md)  
**MES SoT:** [`a-mes-docs/.../32-tech-note-manufacturing-result-and-line-humidity-sot.md`](../../../../a-mes-docs/requirements/tech-notes/32-tech-note-manufacturing-result-and-line-humidity-sot.md)

## Debt

Proto / eng E0 co-locates `humidity_sensor` + `line_humidity_log` in the **case** DB (Flyway V4 shape) and reads them via `lab/messtandin/` (D3). That is a lab stand-in so the honesty path can seed and query RH before mes-api exists.

MES owns humidity. Leaving the stand-in forever makes CASE look like the plant SoT.

## Pay by

1. MES ticket green: tables + read API in a-mes (deferred ticket 01).
2. CASE packet / humidity consumer calls mes-api (sensor or Work Center + time window). Keep empty-window = no invented RH; packet lines stay `HH:mm RH=<n>` with no `(heavy)`.
3. Remove case-DB humidity stand-in tables / seed / `lab/messtandin` humidity path once no E0 lab AC depends on them (or gate lab profile on mes-api test double).
4. Do **not** add humidity columns to `spike` or `spike_failed_result`.

## Close when

- CASE reads Work Center humidity from mes-api (or an agreed MES client).
- Case Flyway is no longer the humidity SoT.
- E2 packet humidity section still green with empty-window honesty.

## Not this debt

- Building MES DDL / API (MES deferred ticket 01).
- Eng E0 shipping the stand-in (required for foundation AC check 3).
