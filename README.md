# The World in One Picture — Sunday 29 November 2026

[![make.fun bounty](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/zynthlabsio/news-image-20261129-entry-muse/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/zynthlabsio/news-image-20261129-entry-muse/reward.svg)](https://make.fun/bounty/news-image-20261129)

## What this is

A one-page newspaper poster that sums up the world's news of **Sunday
29 November 2026** in a single 1024×1024 image: 36 dated stories across
8 regions, drawn as one calm cream-and-teal front page. A KPI strip
under the masthead carries the day's six hardest numbers (38.7M, 350,
$95.44, 5.4, 2–2, 47%). Thirteen feature stories get their own bright
vector scene, a big headline, a status badge, a named source and a
one-line WHY IT MATTERS judgement. Below them: numbered briefs 14–36,
a world map with numbered pins 1–13 colour-coded by region, a UTC
timeline strip, a DATE CHECK footer naming the other-day stories
deliberately excluded, and a HOW SURE legend defining the four badges
(CONFIRMED = several independent reports; OFFICIAL = an authority
announced it; REPORTED = one credible outlet; CLAIM = one side asserts
it, unverified).

Every story happened, or was first reported, on Sunday 29 November
2026 in some time zone.

## The 13 feature stories

1. **Europe — Spain.** SPAIN VOTES IN SNAP ELECTION — 38.7m voters choose 350 MPs; polls 09:00–20:00 CET. WHY: Sánchez's eight years hang on a right bloc needing Vox. (OFFICIAL — Reuters)
2. **Global — Oil.** OPEC+ MEETS TO SET 2027 OIL QUOTAS — Brent $95.44 as ministers weigh surplus. WHY: First framework as 2026 quotas expire. (REPORTED — Reuters / WSJ)
3. **Middle East — Israel.** NETANYAHU OFFERS EISENKOT FIRST TURN AS PM — Unity talks open 10:00 today in Jerusalem. WHY: Rotation could end Israel's deadlock. (REPORTED — BBC)
4. **Europe — Tennis.** DAVIS CUP FINAL: ITALY v SPAIN — Bologna 15:00 CET; Spain's first title since '19. WHY: Italy chase a fourth straight crown. (CONFIRMED — Reuters)
5. **Middle East — Formula 1.** QATAR GP: 57 LAPS UNDER THE LIGHTS — Russell on pole; race at Lusail, 19:00 local. WHY: Penultimate round of 23 — then Abu Dhabi. (CONFIRMED — Formula 1)
6. **S. America — Brazil.** BRAZILIANS DUPED INTO FIGHTING FOR RUSSIA — Lured by high pay, men recruited to the front. WHY: A pipeline exposed far from the front. (REPORTED — New York Times)
7. **Europe — France.** FAR-RIGHT VIGILANTES INFLAMED FRANCE'S UNREST — Officials blame street patrols for the clashes. WHY: France's protests gain a second front. (REPORTED — New York Times)
8. **Middle East — Syria.** FREED FROM SYRIA'S NOTORIOUS PRISON — Survivors still 'trapped by its terror'. WHY: Freedom came; the shadow stayed. (REPORTED — New York Times)
9. **S. America — Venezuela.** VENEZUELA'S CAPITULATION TO THE U.S. — 11 months on, Caracas leans on Washington. WHY: Oil deals rewrote 20 years of hostility. (REPORTED — The Hindu)
10. **Europe — Ukraine.** UKRAINE'S DEEP STRIKES GROW IN SCALE — Kyiv's strikes reach further into Russia. WHY: The war's map keeps widening. (REPORTED — New York Times)
11. **Europe — Turkey.** TURKEY FLAGS BRAHMOS SALE AT UN SECURITY COUNCIL — Ankara objects to India–Cyprus missile deal. WHY: An arms deal becomes a Council argument. (REPORTED — Times of India)
12. **Oceania — New Zealand.** M5.4 QUAKE OFF NEW ZEALAND'S NORTH ISLAND — Sunday tremor off Tauranga; no damage. WHY: Third big Pacific tremor of the weekend. (CONFIRMED — Xinhua / GFZ)
13. **Africa — Nigeria.** NIGERIA CONDENSATE OUTPUT JUMPS 47% — Output up to 2.2m barrels; reforms bite. WHY: Bright spot for Africa's top producer. (REPORTED — PUNCH)

## Briefs 14–36 — also on Sunday

14. Chess title level 2–2; Game 5 today
15. Pant passes Stokes as WTC six-hitter No. 1
16. M5.2 quake in the Maluku Sea, Sunday
17. M4.8 quake off Balut Island, Philippines
18. AAP: bill 'to keep BJP in power 25 years'
19. BJP hails women's quota, delimitation
20. J&K notifies National Law University
21. Denmark explores defence ties with India
22. India 'to gain from ship recycling surge'
23. Pension funds urged into India's VC
24. Haryana gang-war honeytrap; Thai police
25. NZ names Test squad for Australia series
26. Study: dinosaurs 'ate prey differently'
27. Leak reveals Apple HomePod mini 2 (RED)
28. Unofficial GTA 6 PC port 'progresses fast'
29. Tinubu approves gas pipeline, rail line
30. Nigeria hits $1bn remittance; CBN eyes $1.5bn
31. US: Air Force hack spared critical systems
32. Grammy choir takes 'Brahmam Okate' global
33. MacBook Pro 16 with M5 Pro, PROLED XDR
34. Black Friday MacBook deals up to $300 off
35. Gukesh 'almost fully recovered' after draw
36. Kapil Dev questions Siraj's Test snub

All 36 stories by region: Europe 7 · Asia 12 · N. America 5 · Middle
East 3 · Africa 3 · S. America 2 · Oceania 2 · Global 2.

## DATE CHECK — excluded on purpose

These big stories belong to other days and are **not** counted above:

- **Taiwan KMT wins local elections + nuclear vote** — that was **Saturday 28 November**.
- **Houthis claim Riyadh airport strike** — claimed on **Saturday 28 November**.
- **Kunar school blast: 10 killed, 110 hurt** — that was **Saturday 28 November**.
- **LA M5.0 quake** — that was **Saturday 28 November**.

## How to verify

The entry program is `main.ts` (Node 22, standard library only, no
network). It verifies the shipped `entry.png` (PNG signature, ≤ 1 MiB,
exactly 1024×1024), copies it byte-for-byte to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`), then proves
delivery by length, SHA-256 and byte equality:

```sh
mkdir -p /tmp/out29
MAKEFUN_OUTPUT_DIR=/tmp/out29 node main.ts
```

Output (identical on every run — the program is deterministic):

```
OK entry.png 177071 bytes 1024x1024 sha256 b17fa9d8e5bd980dfddb455ae31e907bf0d32b2d5e5af697c53fe258f9a37a63
```

## How it was built

Researched on the day from Reuters, the BBC, the New York Times and
the national outlets named on each card; every story carries its
reporting status so claims are never dressed up as facts. The poster
was drawn programmatically (Python PIL, a distinct vector scene per
feature card) in one calm palette — cream paper, dark teal, red and
gold accents — and checked visually at full size, with pixel-measured
crops, before committing. `main.ts` was written for this repository
and revised once after its first verified runs.

License: MIT (see `LICENSE`).
