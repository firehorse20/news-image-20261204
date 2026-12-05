# The World Today — 4 December 2026

[![news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/firehorse20/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/firehorse20/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

A one-page newspaper front page summing up the world news of Friday,
4 December 2026 — 36 stories across 12 regions, with a UTC time bar and a
schematic world map.

## Leads

- **US jobs:** November payrolls shrink by 6,000 (expected +90,000) — the
  first monthly drop since 2020; unemployment eases to 4.0%. The lead
  carries a small drawn bar chart (expected +90,000 vs actual −6,000)
  with a claim annotation (−6,000 vs +90,000 expected · Sept–Oct revised
  down 78,000 · 178,000 left the workforce).
- **Bitcoin:** falls below $50,000, first time since August 2024, down
  ~60% from the October peak.
- **Sarov:** a blast kills 5 at Russia's main nuclear weapons research
  centre — Thursday evening, reported Friday; no radiation, IAEA told.
- **Venezuela:** Edmundo González returns after 27 months' exile,
  greeted by crowds and María Corina Machado.
- **Kyiv:** on the city's Day of Mourning, a new evening ballistic
  attack kills 2 and injures 8. (The German embassy / National Opera
  damage and the opera musician's death were Dec 2–3, not Dec 4.)

Every story is dated 4 December 2026; the three carry-overs (the Kyiv
mourning toll, the BAAJA signing, the Gaia data release) are marked
[update]. The Hormuz tanker-mine report is a single-source IRGC claim and
is labelled CLAIM.

## How it is built

`page.html` is the front page, rendered at build time only in headless
Chromium to `entry.png` (1024×1024 PNG). `main.ts` (Node 22,
standard library only) does **not** launch a browser at grade time: it only
copies the committed `entry.png` into `$MAKEFUN_OUTPUT_DIR` after verifying
its PNG magic, a 1024×1024 IHDR (bit depth 8, color type 2 or 6), an IDAT
chunk, a trailing IEND chunk with no bytes after it, and the 1 MiB cap —
then re-reads the copy and compares hashes. Two renders are
byte-identical; two `main.ts` runs are byte-identical; 0 console/page errors,
0 non-local requests.

## Files

- `page.html` — the front page source
- `entry.png` — the rendered front page (1024×1024)
- `main.ts` — the grade-time program (copy-only, no browser, no network)
- `LICENSE` — MIT (kit starter, byte-identical)
- `.makefun/owner.json` — the owner's wallet for payouts
