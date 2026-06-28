# Mikvah Calendar — Rules & Calculation Specification

> **Status:** Draft v0.1, reconstructed from domain knowledge of *Hilchos Niddah /
> Taharas Hamishpacha* (Family Purity). The reference app
> (mymikvahcalendar.com / .org) follows **Chabad-Lubavitch minhag** per the
> Alter Rebbe's *Shulchan Aruch*, so this spec encodes that custom by default
> and flags where other customs differ.
>
> ⚠️ **This is a foundation for building software, not a halachic ruling.**
> Every rule below must be verified by a competent Rav and checked against the
> behavior of the existing app before any couple relies on it. Calculation
> errors in this domain have real halachic consequences (`safek d'oraisa`).
> Build a "consult your Rav" / "report a discrepancy" path into the app itself.

---

## 0. Why this is non-trivial

A mikvah calendar is not a simple date+N calculator. It has to:

1. Work entirely on the **Hebrew calendar**, where a "day" runs sunset→sunset.
2. Split each day into two **onos** (day-onah and night-onah) using the user's
   geographic sunrise/sunset.
3. Track an evolving **history of sightings** and derive *anticipated* future
   onset days from that history (the "veset" calculations).
4. Detect when a **fixed pattern (veset kavua)** is established or uprooted,
   which changes the rules.
5. Handle dozens of edge cases (short months, twilight sightings, pregnancy,
   nursing, menopause, kallah, interruptions of the clean days, stains).

---

## 1. Core concepts & vocabulary

| Term | Meaning |
|---|---|
| **Niddah** | Status of ritual impurity beginning when menstrual bleeding is seen. |
| **Veset (pl. vestos)** | The expected/observed time of menstruation; also the *anticipated* date(s) calculated from history. |
| **Onah** | A half-day period. **Onas hayom** = sunrise→sunset (day). **Onas halaylah** = sunset→sunrise (night). Every sighting is tagged with the onah in which it occurred. |
| **Re'iyah** | A sighting of blood (the onset event). |
| **Hefsek Tahara** | The internal bedikah that confirms bleeding has stopped, ending the bleeding phase. |
| **Bedikah** | An internal self-examination with a white cloth (*eid* / *moch*). |
| **Shiva Nekiyim** | The 7 "clean" days counted after a valid hefsek tahara. |
| **Mikvah night** | The night after the 7th clean day, when immersion takes place. |
| **Perishah / Onas Perishah** | The separation required around an anticipated veset. |
| **Veset Kavua** | A *fixed* (established) veset — created by 3 consecutive matching cycles. |
| **Veset she'eino kavua** | A non-fixed veset — the routinely-calculated anticipations. |
| **Haflagah** | The interval (in days) between two consecutive onsets. |
| **Yom HaChodesh** | The Hebrew day-of-month of the onset, anticipated in the next month. |
| **Onah Beinonis** | The "average" 30-day anticipation. |
| **Kesem** | A blood stain (separate body of law from sightings/anticipations). |

**Day boundaries (critical):**
- The Hebrew date increments at **shkiah (sunset)**.
- Night-onah = sunset → next sunrise. Day-onah = sunrise → sunset.
- **Mikvah / immersion** is only at night, after **tzeis hakochavim** (nightfall).
- A sighting during **bein hashmashos** (twilight, sunset↔nightfall) is treated
  as a *safek* and handled stringently (counts toward both adjacent onos).

---

## 2. Required inputs

### 2.1 Per-user configuration
- **Location** (lat/long or city) — to compute sunrise, sunset, and nightfall.
  Used for onah boundaries *and* the mikvah-night time.
- **Custom / minhag**: default **Chabad**. (Other presets: General Ashkenaz,
  Sephard. Affects items flagged "minhag-dependent" below.)
- **Minimum-days setting**: default **5** (Chabad/Ashkenaz). Some Sephardim 4.
- **Stringency toggles** (see §7), e.g. observe day 31, Or Zarua, full-day vs
  onah-only observation, twice-daily bedikos.
- **Life-stage mode**: Regular / Kallah (bride) / Pregnant / Nursing /
  Menopause / Irregular. These suspend or alter anticipations (§8).

### 2.2 Per-event inputs
- **Onset of period** → Hebrew date + **onah** (day or night) + civil timestamp.
- **Hefsek Tahara** → date + result (clean / not clean) + optional moch dachuk.
- **Daily bedikos during the 7 clean days** → date + onah + result.
- Optional: **kesem (stain)** reports, **bedikah on an anticipated veset day**,
  hargashos / physical symptoms (for veset ha'guf).

---

## 3. The bleeding → mikvah pipeline

For a single cycle, given an onset:

### 3.1 Minimum wait ("hamtana")
- The **day of onset counts as day 1**.
- Hefsek tahara may be performed **no earlier than the 5th day** (default
  Chabad/Ashkenaz), and only after bleeding has visibly stopped. If bleeding
  continues past day 5, the hefsek is delayed until it stops.
- Rationale: even a same-day stop still requires the 5-day minimum.

### 3.2 Hefsek Tahara
- An internal bedikah with a clean white cloth, performed **before shkiah**
  (sunset) on the hefsek day, after flow has visibly ceased.
- If clean → the 7 clean days begin **the next Hebrew day** (after that sunset).
- **Moch dachuk**: a second cloth inserted before sunset and retained until
  after nightfall on the hefsek day (customary; configurable as required).
- If not clean → no count begins; repeat on a later day.

### 3.3 Shiva Nekiyim (7 clean days)
- 7 consecutive clean days, day 1 = the day after a valid hefsek.
- **Bedikos**: ideally **twice daily** (after sunrise + before sunset). Minimum
  per the lenient view = day 1 and day 7; **Chabad is machmir for all 7 days**.
  Make the schedule configurable, default twice-daily all 7.
- **Interruption**: if blood (or an invalidating kesem) is found during the 7
  days, the clean count is broken. Re-evaluate from the new sighting (new
  minimum wait + new hefsek), per Rav guidance. The app should flag, not
  silently auto-reset, because the halachic handling can vary.

### 3.4 Mikvah night
- Immersion takes place on the **night following the 7th clean day**, i.e.
  after **tzeis hakochavim** at the end of day 7.
- Not before nightfall. Display the earliest permitted time for the user's
  location, plus any "if you cannot go tonight" guidance (Rav-dependent).

---

## 4. Anticipating the next period — `veset she'eino kavua`

After an onset, the app must compute the **anticipated onos** for the *next*
period. On each, the couple separates (perishah) for that onah and the woman
does a bedikah; if nothing is seen and a bedikah was done, the day is uprooted.

By default (Chabad/Ashkenaz) **only the specific onah** of the original sighting
is observed (the matching 12-hour period), **not the full 24-hour day** — this
is a minhag-dependent toggle (some require the whole day).

Three anticipations are always calculated from the most recent onset(s):

### 4.1 Onah Beinonis (the "30th day")
- The 30th day from onset, **counting the onset day as day 1**.
- Observed at the **same onah** as the onset.
- **Chabad/common practice also observes the 31st day** (toggle, default ON).
- **Or Zarua** stringency: also observe the *onah before* the anticipated onah
  (toggle, default OFF — confirm with Rav for Chabad).

### 4.2 Yom HaChodesh (day of the Hebrew month)
- The **same Hebrew day-of-month** in the following month, same onah.
  - Onset on 5 Nissan → anticipate 5 Iyar.
- **Short-month edge case:** if onset was on the **30th** of a month and the
  next month has no 30th (only 29 days), the standard handling is to observe
  **Rosh Chodesh (the 1st of the next month)** in its place — confirm exact
  treatment with Rav, and surface the ambiguity in the UI.

### 4.3 Haflagah (the interval)
- The number of days between the **previous onset and the current onset**,
  counting the previous onset day as day 1 (i.e., inclusive count).
  - Previous onset 1 Nissan, current onset 29 Nissan → haflagah = 29 → next
    anticipated onset = 29 days from the current onset.
- Observed at the **same onah** as the most recent onset.
- Requires at least two onsets in history; the first-ever cycle has no haflagah.

> **Counting conventions are a frequent source of off-by-one bugs.** Lock these
> down against the existing app: does day-of-onset count as day 1 for haflagah
> (yes, traditional), and is the anticipated day inclusive or exclusive? Write
> unit tests for each.

---

## 5. Fixed veset — `veset kavua`

A **fixed veset** overrides the routine anticipations and carries stricter
obligations (e.g. mandatory bedikah, and in some cases the veset is not uprooted
merely by one clean onah).

### 5.1 Establishment (kevius)
- Established after **3 consecutive cycles** following the same rule:
  - **Veset HaChodesh** — same Hebrew day-of-month 3× in a row.
  - **Veset Haflagah** — same interval 3× in a row.
  - **Veset HaGuf** — same physical symptom (e.g. cramps, specific sensation)
    preceding onset 3× in a row.
  - **Veset HaDilug** — a regular *skipping/incrementing* interval pattern
    (e.g. 30, 31, 32…) — advanced; implement after the basics.
- Combination rules (interval + body symptom, etc.) exist — defer to Rav.

### 5.2 Uprooting (akirah)
- A fixed veset is uprooted after it **fails to occur 3 consecutive times**,
  each time with a bedikah performed on the anticipated onah showing clean.
- While a fixed veset exists, the routine `she'eino kavua` calculations are
  modified — confirm precedence rules with Rav.

### 5.3 What the app must track
- Rolling detection of kevius (look back over the sighting history each cycle).
- Active fixed veset(s) and their state (establishing / established / uprooting).
- Clear UI indication when a kevius is forming or about to be uprooted.

---

## 6. Calculation engine — implementation notes

### 6.1 Date & astronomical math
- **Hebrew⇄Gregorian conversion** (use a vetted library, e.g. `@hebcal/core`).
- **Sunrise / sunset / tzeis** per location (e.g. `KosherZmanim`). These define:
  - onah boundaries (day vs night),
  - the Hebrew date rollover (sunset),
  - the earliest mikvah time (nightfall after day 7).
- Hebrew **month lengths vary (29/30)** and leap years add Adar II — Yom
  HaChodesh logic must use real month lengths, not assume 30.

### 6.2 Onah model
- Represent every time-tagged event as `{ hebrewDate, onah: 'day'|'night' }`.
- Provide a function `onahOf(timestamp, location)` and its inverse
  `onahWindow(hebrewDate, onah, location) → {start, end}`.
- Handle **bein hashmashos** as a flagged `safek` that maps to both onos.

### 6.3 Suggested data model
```
Sighting        { id, hebrewDate, onah, civilTime, notes }
Cycle           { onsetSightingId, minWaitEndsOn, hefsek, cleanDays[], mikvahNight }
Bedikah         { date, onah, context: 'hefsek'|'7clean'|'veset', result }
Veset(predicted){ type: 'beinonis'|'chodesh'|'haflagah'|'kavua', date, onah,
                  status: 'upcoming'|'observed'|'uprooted'|'occurred' }
FixedVeset      { type, signature, occurrences, state }
UserConfig      { location, minhag, minDays, stringencies{}, lifeStage }
```

### 6.4 Per-onset processing (high level)
1. Record the sighting (date + onah).
2. Open a cycle: compute `minWaitEndsOn` (onset + 4 days; hefsek allowed day 5+).
3. After hefsek confirmed clean → schedule 7 clean days + bedikah reminders.
4. After day 7 → compute mikvah night time for the location.
5. Compute the three anticipations (Beinonis(+31/OrZarua), Chodesh, Haflagah)
   for the *next* period and schedule perishah + bedikah reminders.
6. Re-run kevius detection over history; update fixed-veset state.
7. Each anticipated onah that passes with a clean bedikah → mark uprooted.

---

## 7. Configurable stringencies (minhag toggles)

| Toggle | Default (Chabad) | Notes |
|---|---|---|
| Minimum days before hefsek | 5 | Sephard 4. |
| Observe day 31 (with Onah Beinonis) | ON | |
| Or Zarua (onah before) | OFF | Confirm for Chabad. |
| Observe full day vs onah only | onah only | Some require both onos. |
| Bedikos during 7 clean days | twice daily, all 7 | Lenient: day 1 & 7 only. |
| Moch dachuk required at hefsek | ON | |
| "Explain all calculations" mode | ON | Reference app exposes this; show the derivation of every date. |

---

## 8. Life-stage modes (suspend / alter anticipations)

- **Kallah (bride):** first cycle has its own treatment; collect wedding date.
- **Pregnant:** after onset of pregnancy is recognized (commonly ~3 months /
  *hukar ubbarah*), routine vesonos are **suspended** per many opinions.
- **Nursing:** vesonos commonly suspended through the nursing period (often up
  to ~24 months) — minhag/Rav dependent.
- **Menopause / advanced age (`mesuleket damim`):** special leniencies.
- **Irregular:** no haflagah/chodesh pattern yet — only Onah Beinonis applies.

In suspended modes the app should clearly state anticipations are paused and
why, and resume them correctly afterward (e.g. first onset after birth/weaning).

---

## 9. Kesamim (stains) — separate module

Distinct body of law from sightings/anticipations, but the app should at least
let users report a stain and route to guidance. Key factors (Rav-dependent):
- Size threshold (**a *gris*** ≈ ~19–20 mm diameter is the classic measure).
- **Surface/color**: a stain found on a **colored** garment, or on something
  not *mekabel tumah*, is generally lenient; on **white** material it matters.
- Whether it can be attributed to an external cause.

Do **not** auto-rule on kesamim — present the questions and a "ask your Rav"
outcome.

---

## 10. Edge cases / test matrix (build unit tests for each)

- Onset during **bein hashmashos** (safek onah).
- **Haflagah counting** boundaries (inclusive day-of-onset; off-by-one).
- **Yom HaChodesh** when onset = 30th and next month has 29 days.
- **Yom HaChodesh** across Adar I / Adar II in a leap year.
- Hefsek delayed because bleeding continues past day 5.
- **Interruption** of the 7 clean days (blood/kesem on day 3, etc.).
- Mikvah night when **day 7 ends on Shabbos/Yom Tov** (timing/practical notes).
- Kevius forming, then broken on the 3rd cycle.
- Uprooting a fixed veset over 3 clean anticipated onos.
- Date math across the secular ↔ Hebrew midnight/sunset offset.
- Locations at extreme latitudes where sunset/nightfall calc is unusual.

---

## 11. Open questions to confirm against the existing app & a Rav

1. Exact **onah-vs-full-day** observation rule the current app uses for each
   anticipation type.
2. Whether **Or Zarua** is observed by default in the Chabad setting.
3. Precise **30th-on-a-short-month** Yom HaChodesh handling.
4. Haflagah **counting convention** (inclusive of onset day — assumed yes).
5. Behavior when the **7 clean days are interrupted** (auto vs prompt).
6. Pregnancy/nursing **suspension thresholds and resumption** logic.
7. Any **fixed-veset precedence** rules over the routine anticipations.
8. The full list of **settings/stringencies** the current app exposes.

> Fill these in directly from the live app once we can either access its source
> or you confirm each behavior, then promote this doc from "draft" to the
> authoritative spec the new app is built against.
