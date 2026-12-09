# Geographic-nexus rubric

Coverage: **Southeast Asia** (Singapore, Indonesia, Vietnam, Thailand, Malaysia, Philippines, Cambodia, Myanmar, Laos, Brunei, Timor-Leste), **Korea**, **Hong Kong**, **Taiwan**, **Japan**, **China**, and **Australia as a supporting region only**. Vocabularies live in `config.json › geo.regions`.

## Supporting-only regions
`config.json › geo.supporting_only` lists regions that **cannot carry inclusion on their own**. They count only alongside evidence in at least one other coverage region.

**Australia has been supporting-only since 2026-12-09.** An Australian founder or an Australia-based company is in scope only when someone on the team also ties to Southeast Asia, Korea, Hong Kong, Taiwan, Japan or China. Australian founders with no tie to the rest of APAC are out of scope.

This applies at every criterion, A through F. A company headquartered in Sydney is **not** Confirmed via A if Australia is the only region in its evidence — it is excluded, with its Australian evidence still recorded so the decision is auditable.

Worked examples:
- Brisbane-based company, three University of Queensland founders, nothing else: **excluded**. Australia only.
- Founder based in Sydney who also held Singapore and Hong Kong roles: **included**. Australia plus Southeast Asia and Hong Kong.
- Australian Army service and a University of Sydney degree, plus a Singapore-located role: **included**. The Singapore role is what qualifies it; the Australian evidence supports.
- Founder whose only non-Australian signal is a one-week summit or a single exchange term in another coverage region: that signal is a thin proxy, so it does **not** rescue the entry. Appendix.

`scripts/ycscout.py` enforces this in `registry-upsert`: a record with `included: true` whose `regions` are all supporting-only is written back with `included: false`, `in_main_list: false` and `excluded_reason: "supporting_only_regions"`, and the command returns a `warning`. Do not work around the guard — if the rule should change, change `geo.supporting_only`.

## The inclusion test
A company is included when at least one of these is true:

| # | Criterion | How it is established | Tier if this is the only evidence |
|---|---|---|---|
| A | **Company is based in a coverage region** | Harmonic `location`, YC `all_locations`, or a stated HQ in the description | Confirmed |
| B | **A founder's stated nationality or origin is in a coverage region** | A demonym or origin phrase used as identity in the YC blurb, Harmonic description, founder headline or bio: "Vietnamese founder", "I am Taiwanese", "born and raised in Jakarta". See `geo.demonym_rules`. | Confirmed |
| C | **A founder is currently based in a coverage region** | Harmonic person `location` or the location on their current role | Confirmed |
| D | **Formative ties**: national service, high school, or undergraduate degree in a coverage region | education and experience entries | Likely (origin proxy) |
| E | **Worked in a coverage region** or at an employer headquartered there | experience `location`, employer in `employers_hq` | Likely |
| F | **Market or operations** in a coverage region | descriptions naming the region as customers or operations | Likely |

Anything else is excluded and goes to the appendix with an empty evidence list. Evidence that lands only in a supporting-only region is also excluded — see above.

## Absolute rules
- Nationality is never inferred from a name, photo, surname or language. Criterion B needs a quotable phrase. If the phrase is an ethnicity descriptor in a diaspora context ("Korean-American", "Chinese-Canadian") or a language, it is **not** B; record it under D or E only if other facts support it, otherwise ignore.
- Every evidence string names the source, the field, the value, the dates, and the region: `Harmonic › founder Kingston Kuan › education: National University of Singapore (2019–2023) → Southeast Asia`.
- Region attribution comes from the vocabulary hit, not from judgement. A founder who studied at UNSW and worked at Grab has evidence in two regions; list both.
- Recency decay applies to D and E only: multiply by `0.5 ** (years_since_end / recency_halflife_years)`. A, B and C do not decay.

## Points (for ordering and confidence; the tiers gate the report)

| Criterion | Base | Cap |
|---|---:|---:|
| A company based in region | 40 | 40 |
| B stated nationality or origin | 40 | 40 per founder, 60 team |
| C founder currently based in region | 35 | 35 per founder |
| D national service | 30 | 30 |
| D high school or undergraduate degree | 25 | 35 across founders |
| E work located in region | 20 per distinct employer | 30 |
| E employer headquartered in region, role elsewhere | 15 | 20 |
| F market or operations in region | 20 | 20 |
| Second founder independently qualifying | 10 | 10 |

Tiers: **Confirmed** ≥ 60 or any of A, B, C present; **Likely** 35–59 or only D/E/F present; **Weak** < 35, appendix only.

## Output record
```json
{
  "included": true,
  "inclusion_reasons": [
    {"who": "company", "criterion": "A", "label": "Company based in Singapore", "region": "Southeast Asia", "source": "Harmonic › location.country: Singapore"},
    {"who": "Kingston Kuan", "criterion": "D", "label": "Studied at NUS; Singapore-located roles at Jane Street", "region": "Southeast Asia", "source": "Harmonic › education (2019–2023); experience: Jane Street, Singapore (2023–2025)"},
    {"who": "Brandon Ong", "criterion": "D", "label": "Republic of Singapore Air Force (2015–2017); PhD NTU", "region": "Southeast Asia", "source": "Harmonic › experience; education"}
  ],
  "primary_reason": "A · Company based in Singapore",
  "nexus_score": 86, "nexus_tier": "confirmed",
  "regions": ["Southeast Asia"],
  "current_location": {"company": "Singapore", "founders": {"Kingston Kuan": "Singapore", "Brandon Ong": "Singapore"}},
  "evidence_observed_at": "2026-09-22"
}
```

## Worked contrasts
- Founder with a Vietnamese-looking surname, MIT, US roles, US HQ, no stated origin: **excluded**, empty evidence. A name is not evidence.
- Founder whose YC blurb says "grew up in Ho Chi Minh City", now in New York, US HQ: **Confirmed via B** (stated origin), primary reason "B · Vietnamese origin, stated in YC profile".
- Founder with Tsinghua undergraduate and Tencent roles in Shenzhen, now in San Francisco, US HQ, no stated nationality: **Likely via D and E**, primary reason "D · Undergraduate at Tsinghua (proxy for Chinese origin)". The write-up says "proxy", not "Chinese".
- Company HQ Sydney, both founders American by stated bio: **excluded**. Australia is supporting-only, and no other coverage region appears. Before 2026-12-09 this was Confirmed via A.
- Company HQ Sydney, one founder previously based in Jakarta: **included**, primary reason the Southeast Asia tie; the Australian HQ is recorded as supporting evidence.
