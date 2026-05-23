# RuminantRx Compliance Suite — Jurisdiction & Drug Class Coverage Matrix

**Last updated:** 2025-11-08 (me, 2am, coffee #4)
**Version:** 2.1.4 (changelog says 2.1.2, one of those is wrong, not fixing tonight)
**Maintained by:** @kellervandijk + theoretically @prashanth but he hasn't touched this since August

---

> ⚠️ This doc is aspirational in places. Cells marked `PARTIAL` mean "it runs but Teodora hasn't signed off."
> Cells marked `TODO` mean "on the roadmap" which means "ask me again in Q2."
> Do NOT use this as legal advice. I'm a programmer. My cows aren't even real.

---

## 1. Supported Jurisdictions

| Jurisdiction | Status | Reg Framework | Notes |
|---|---|---|---|
| United States (federal) | ✅ LIVE | AMDUCA / VFD / FDCA | 21 CFR 530 withdrawal tables hardcoded, see `src/calc/us_federal.rs` |
| United States — California | ✅ LIVE | CA SB 27 + federal overlay | extra logging req, CR-2291 |
| United States — Iowa | ✅ LIVE | Iowa Code § 204 | same as federal, no deviation found |
| United States — Texas | ⚠️ PARTIAL | federal + TAHC rules | TAHC organic exemption not wired up yet, JIRA-8827 |
| United States — Kansas | ⚠️ PARTIAL | federal | missing feedlot-specific multiplier, ticket #441 |
| Canada (federal) | ✅ LIVE | Health Canada DRUG_CLASS_REG — updated March 2024 | |
| Canada — Alberta | ✅ LIVE | provincial overlay on HC | Dmitri reviewed, looks okay |
| Canada — Quebec | ⚠️ PARTIAL | French label req not implemented | francophone label generation blocked since March 14 |
| European Union | 🔴 TODO | Reg (EU) 2019/6 | massive. not started. someone please |
| United Kingdom | 🔴 TODO | VMR 2013 + post-Brexit cascade | see note below |
| Australia | ⚠️ PARTIAL | APVMA withdrawal schedules | only beef cattle, dairy blocked on #509 |
| New Zealand | 🔴 TODO | ACVM Act 1997 | Fatima said she'd look at this "next sprint" (that was in July) |
| Brazil | 🔴 TODO | MAPA IN 55/2012 | |
| Mexico | 🔴 TODO | NOM-064-ZOO-2000 | |

**Note on UK:** post-Brexit the VMD did something weird with cascade rules that doesn't map cleanly onto our jurisdiction tree. opened issue but no one's touched it. might need to restructure the whole parent/child jurisdiction model. не сейчас.

---

## 2. Drug Class Coverage

| Drug Class | Subclass | US Federal | Canada | EU | Australia |
|---|---|---|---|---|---|
| β-lactams | Penicillins | ✅ | ✅ | ❌ | ⚠️ |
| β-lactams | Cephalosporins | ✅ | ✅ | ❌ | ⚠️ |
| β-lactams | Cephalosporins (3rd/4th gen) | ✅ | ⚠️ | ❌ | ❌ |
| Aminoglycosides | Gentamicin | ✅ | ✅ | ❌ | ❌ |
| Aminoglycosides | Neomycin | ✅ | ✅ | ❌ | ⚠️ |
| Aminoglycosides | Streptomycin | ✅ | ✅ | ❌ | ❌ |
| Tetracyclines | Oxytetracycline | ✅ | ✅ | ❌ | ✅ |
| Tetracyclines | Chlortetracycline | ✅ | ✅ | ❌ | ✅ |
| Tetracyclines | Doxycycline | ⚠️ | ⚠️ | ❌ | ❌ |
| Macrolides | Tylosin | ✅ | ✅ | ❌ | ⚠️ |
| Macrolides | Tulathromycin | ✅ | ✅ | ❌ | ⚠️ |
| Macrolides | Gamithromycin | ✅ | ⚠️ | ❌ | ❌ |
| Fluoroquinolones | Enrofloxacin | ✅ | ✅ | ❌ | ❌ |
| Fluoroquinolones | Danofloxacin | ✅ | ⚠️ | ❌ | ❌ |
| Sulfonamides | various | ✅ | ✅ | ❌ | ⚠️ |
| Ionophores | Monensin | ✅ | ✅ | ❌ | ✅ |
| Ionophores | Lasalocid | ✅ | ✅ | ❌ | ✅ |
| Lincosamides | Lincomycin | ⚠️ | ⚠️ | ❌ | ❌ |
| Phenicols | Florfenicol | ✅ | ✅ | ❌ | ⚠️ |

> doxycycline is weird. the FARAD tables don't fully agree with the label, I picked one, filed it under "good enough for now" (2023-09-01, still good enough for now)

---

## 3. Withdrawal Calculation Methodologies

### 3a. Method Inventory

| Method ID | Name | Description | Used In |
|---|---|---|---|
| `CALC_LABEL` | Label Standard | Flat label withdrawal, no adjustment | most US drugs |
| `CALC_FARAD` | FARAD Extrapolation | Uses FARAD tissue residue data, WDI-based | off-label US |
| `CALC_WEIGHT_ADJ` | Weight-Adjusted | Scales withdrawal by bodyweight deviation from label range | experimental, only Kansas feedlot path |
| `CALC_ROUTE_MOD` | Route Modifier | Adjusts for route-of-admin deviation (e.g. SQ vs. IM) | US + Canada |
| `CALC_STACKING` | Drug Stacking | Multiple concurrent drugs, takes max withdrawal of set | US only, partial Canada |
| `CALC_HC_SCHEDULE` | Health Canada Schedule | Direct table lookup against HC published schedules | Canada |
| `CALC_COMBO` | Combination Product | Handles fixed-ratio combo drugs, applies blended WDT | US only right now |

### 3b. Method Selection Logic

```
animal_record
  → identify jurisdiction(s)
  → for each drug on record:
      if off-label use flagged → CALC_FARAD (where available) else WARN
      if multi-drug → run CALC_STACKING over results
      if bodyweight outside label range → apply CALC_WEIGHT_ADJ
      → return max(all applicable withdrawals) + safety_buffer_days
```

`safety_buffer_days` is currently hardcoded at `3` for US, `2` for Canada. Teodora wants it configurable per-customer. ticket #502. I'll get to it.

### 3c. Known Gaps and Weird Edge Cases

- **Combination products with unlisted ratios** — if you have a compound pharmacy product we basically give up and return `CALC_LABEL` with a big scary warning. this is legally defensible but scientifically sad
- **Extralabel dairy cattle** — ELDU in dairy is almost always prohibited in US, but we still get vets trying to log it. right now we throw a hard block. might need a "vet override with liability acknowledgment" flow. see #488
- **Feedlot vs. cow-calf** — the weight adjustment factors are different. we use feedlot by default if facility_type is unset, which is probably wrong. TODO: ask Dmitri about this
- **Organic certification overlap** — if a customer is certified organic and logs a prohibited drug, we warn but don't block. @prashanth said this was intentional. I don't remember that conversation. either way, USDA NOP says it's the producer's problem not ours
- **Import/export crossing jurisdictions** — animal treated in Canada, slaughtered in US: we apply US withdrawal. is that right? probably? no one has asked yet

---

## 4. Safety Buffer Configuration

| Jurisdiction | Default Buffer (days) | Configurable? | Notes |
|---|---|---|---|
| US Federal | 3 | 🔴 not yet | |
| Canada | 2 | 🔴 not yet | |
| California | 3 | 🔴 not yet | CA adds its own 1-day on top |
| Australia | 5 | 🔴 not yet | APVMA conservative, hardcoded high |

TODO: #502, see above. the enterprise customers are asking for this every call.

---

## 5. Audit Trail & Reporting Compliance

| Feature | Status | Notes |
|---|---|---|
| Withdrawal event logging | ✅ | timestamped, immutable, Postgres |
| VFD record linkage | ✅ | US only |
| CCIA tag integration | ⚠️ PARTIAL | Canada, read-only, write back blocked on API contract |
| NLIS integration | 🔴 TODO | Australia. the NLIS API docs are a nightmare honestly |
| Slaughter date alerting | ✅ | this is the whole point of the product |
| Export-compliant PDF reports | ⚠️ PARTIAL | US done, Canada formatting review pending |
| 21 CFR Part 11 e-signature | 🔴 TODO | enterprise tier feature, not started |

---

## 6. Testing Coverage by Jurisdiction

| Jurisdiction | Unit tests | Integration tests | Real data validation |
|---|---|---|---|
| US Federal | ✅ | ✅ | ✅ (partnered with 3 feedlots, 2024) |
| Canada | ✅ | ✅ | ⚠️ (one Alberta pilot, n=847) |
| California | ✅ | ⚠️ | ❌ |
| Texas | ⚠️ | ❌ | ❌ |
| Australia | ⚠️ | ❌ | ❌ |
| Others | ❌ | ❌ | ❌ |

n=847 in Alberta is actually a real number I'm proud of. calibrated the weight-adjustment multiplier against that cohort specifically and it holds up. не трогай.

---

## 7. Planned Additions (Roadmap Promises I've Made)

- [ ] EU Reg 2019/6 — "this year" (said in 2024, now it's 2025, вы знаете как это бывает)
- [ ] UK VMD cascade — after EU, probably
- [ ] Mexico MAPA — Q3 2025 according to the deck Fatima showed investors. 제발
- [ ] Brazil — same deck. same problem
- [ ] 21 CFR Part 11 e-signatures — enterprise only, after #502
- [ ] Configurable safety buffers (#502) — this is overdue, I know, I know
- [ ] Mobile push alerts for withdrawal breach — on the board
- [ ] EHR integration (VetOne, DVMAX) — would be huge, no ETA

---

*If something in this doc is wrong, open an issue or ping me directly. Don't just silently fix it — the methodology decisions here have context I haven't fully written down yet.*

*— K. van Dijk*