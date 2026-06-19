# EMPIRICAL MACROECONOMICS ONBOARDING TEMPLATE
## A Structured Pre-Session Checklist for Empirical Work

**Date Created:** May 23, 2026  
**Purpose:** Replicate empirical exercise of Tian(2026). "The Making of Political Fossils" 

---
## SECTION 1 — RESEARCH QUESTION AND QUESTION TYPE

### (a) State the Research Question Precisely

**Research Question:**  
Can the political fossilisation model — where education increases voter turnout, generating a political feedback loop that amplifies intergenerational inequality — quantitatively account for the observed patterns in intergenerational earnings persistence in the US, and what value of the turnout-bias exponent δ is consistent with empirical education-turnout gradients?

---

### (b) Classify the Question Using the Best Practices Taxonomy

**Primary Question Type:**  
☒ **Model-Data Fit / Quantitative Plausibility**  
   *Goal: Assess whether the political fossilisation mechanism can quantitatively replicate the observed level (and trend) of intergenerational earnings persistence in the US and across OECD countries (Great Gatsby Curve).*

**Secondary Question Type(s):**  
☒ **Structural Parameter Identification**  
   *Goal: Identify the turnout-bias exponent δ from education-turnout gradients in CSES/CPS data and determine whether δ > δ* (the fossilisation threshold).*

---

### (c) What Does Success Look Like?

**Success Criterion:**  
1. **Threshold identification**: Derive the analytic expression for δ* (the fossilisation threshold) as a function of other calibrated parameters (a, γ, τ, σ²).
2. **δ calibration**: Calibrate δ from observed education-turnout gradients such that it surpasses δ* under the US baseline calibration.
3. **Quantitative plausibility**: The calibrated model generates an IGE in the range 0.4–0.6 (matching available US estimates) and replicates the Great Gatsby Curve slope across OECD countries (Rauh 2017 explains 27% of IEE variation via turnout).
4. **Robustness**: Results survive alternative values of γ (intergenerational persistence parameter).

**Failure would look like:**  
- δ calibrated from data falls below δ* → the fossilisation mechanism is quantitatively implausible.
- The model generates IGE values far from the 0.4–0.6 range regardless of δ.
- Results are highly sensitive to γ within its plausible range (0.3–0.6).

---

## SECTION 2 — MODEL SPECIFICATION SUMMARY

### (a) Model Class

☒ Overlapping Generations (OLG)  
☐ Representative Agent DSGE  
☐ Heterogeneous Agent (HANK)  
☐ Other: ___________

**Number of Periods per Life:** 2 (Young, Old)  
**Agents:** Continuum of dynasties indexed by i, each living 2 periods. Heterogeneous in inherited human capital h_{i,t}.

### (b) Key Mechanisms and Frictions

| # | Mechanism | Description |
|---|-----------|-------------|
| 1 | Human capital formation | h_{i,t+1} = A · exp(a·e_{i,t}) · h_{i,t}^γ · exp(E_{i,t}), with E ~ N(0, σ²) |
| 2 | Endogenous voter turnout | Participation cost K_{i,t} = k₀ · h_{i,t}^{-δ} → higher h reduces cost → more turnout |
| 3 | Probabilistic voting / political weights | Effective weight w_{i,t} = h_{i,t}^δ / ∫ h_j^δ dj |
| 4 | Transfer allocation | Government maximises politically-weighted sum of utilities → interior solution Φ_Y = Φ_O |
| 5 | Political feedback loop | High-h agents → more political weight → more transfers → higher return to h → compounding inequality |
| 6 | Credit constraint | Young agents invest all disposable income in human capital |

### (c) Functional Forms

- **Utility:** Logarithmic: U = log(c_{i,t}) + β·log(c_{i,t+1})
- **Human Capital Production:** h_{i,t+1} = A · exp(a·e_{i,t}) · h_{i,t}^γ · exp(E_{i,t})
- **Participation Cost:** K_{i,t} = k₀ · h_{i,t}^{-δ}
- **Political Weight (normalised):** w_{i,t} = h_{i,t}^δ / ∫ h_j^δ dj

### (d) Market Clearing and Government Budget

- **Labour market:** Competitive, wage w (normalised or exogenous).
- **Government budget:** T_{y,t} + T_{o,t} = τ · w · h̄_t (total tax revenue = flat tax τ on labour income)
- **Transfer share:** Ω_t = T_{y,t} / (τ · w · h̄_t), determined by political equilibrium condition Φ_Y = Φ_O.

### (e) Shock Structure

| Shock | Process | Distribution | Role |
|-------|---------|-------------|------|
| E_{i,t} | i.i.d. across agents and time | N(0, σ²) | Idiosyncratic shock to human capital production; generates within-cohort dispersion |

### (f) State Variables and Law of Motion

- **Individual state:** h_{i,t} (inherited human capital)
- **Aggregate state:** Distribution of h across agents (determines h̄_t, political weights, transfer allocation)
- **Law of motion for log h:** log h_{i,t+1} = log A + a·e_{i,t} + γ·log h_{i,t} + E_{i,t}
- **Key dynamics:** Whether the cross-sectional variance of log h grows or converges depends on δ vs. δ*

---

## SECTION 3 — PARAMETER TABLE

### (a) Externally Calibrated Parameters

| Parameter | Symbol | Value | Target/Source | Notes |
|-----------|--------|-------|---------------|-------|
| Discount factor | β | **0.294** | Annual ρ = 0.96, compounded over 30-year generation: β = 0.96³⁰ ≈ 0.294 | Standard OLG practice (de la Croix & Michel 2002; Glomm & Ravikumar 1992). Alternative: ρ = 0.97 → β ≈ 0.40 |
| Investment elasticity | a | **0.08** | Mincer return to schooling ≈ 0.06–0.10/year (Card 1999; Psacharopoulos & Patrinos 2018). Baseline: 0.08/year. Variable e_t measured in years of schooling. | If model interprets e as share of income, rescale: a_model = 0.08 × (avg years schooling / disposable income share). See mapping note below. |
| Intergenerational persistence | γ | **0.45 (baseline)** | Davis & Mazumder (2026) bias-corrected IGE for 1948–53 cohorts = 0.41; for 1961–64 cohorts = 0.58. Midpoint ≈ 0.50. However, γ in the model captures DIRECT persistence (parental h → child h), which is ONE component of IGE alongside the political feedback channel. Set γ < IGE. Baseline γ = 0.45. | Robustness range: γ ∈ {0.30, 0.40, 0.45, 0.50, 0.60} |
| Tax rate | τ | **0.25** | US effective tax rate on labour income ≈ 25% (OECD 2023). OECD average ≈ 34%. | US-primary calibration uses 0.25; cross-country uses country-specific rates. |
| TFP | A | **1.0 (normalisation)** | Normalised. In relative/log-linear model, A scales levels but not dynamics of inequality. | Does not affect δ* or relative dynamics. |
| Wage | w | **1.0 (normalisation)** | Normalised. Competitive labour market with h as efficiency units. | w cancels in the normalised political weight and transfer share expressions. |
| Idiosyncratic shock variance | σ² | **0.30** | Residual log-earnings variance ≈ 0.20–0.40 in US cross-section (Heathcote, Storesletten & Violante 2010). Baseline: 0.30. | This is the within-cohort, within-period innovation variance. Robustness: σ² ∈ {0.20, 0.30, 0.40}. |

#### Period-Length Interpretation

**Standard OLG practice adopted:** 1 model period = 30 years = one generation.

- **Rationale:** Following de la Croix & Michel (2002), Glomm & Ravikumar (1992), and the bulk of the intergenerational mobility OLG literature, each period represents the time from when a young agent begins adult life (~age 20) to when they produce the next generation (~age 50).
- **Implications for β:** Annual discount factor ρ ∈ [0.96, 0.98] → β = ρ³⁰ ∈ [0.29, 0.55]. Baseline: β = 0.96³⁰ ≈ 0.294.
- **Implications for a:** The Mincer return is ~0.08 per year of schooling. If e_t in the model is measured in years of schooling (0 to ~20 years available during youth), then a = 0.08 directly, and the human capital gain from education is exp(0.08 × years) — e.g., 16 years → exp(1.28) ≈ 3.6× multiplier.
- **Implications for γ:** The model's γ captures direct parent-to-child human capital transmission over a 30-year generation. Davis & Mazumder (2026) estimates the total IGE (which includes political feedback) at 0.41–0.58. The model's γ should be SET BELOW the total IGE because the political channel (via δ) generates additional persistence on top of γ. Baseline: γ = 0.45.

### (b) Parameters to Be Identified / Calibrated in This Session

| Parameter | Symbol | Identification Source | Method |
|-----------|--------|---------------------|--------|
| **Turnout-bias exponent** | δ | Education-turnout gradient from CSES Module 5 / CPS data | Calibration: match the log-linear slope of P(vote) on education to model-implied relationship |
| Participation cost constant | k₀ | Level of voter turnout (US average ~55–60%) | Calibration: match unconditional turnout probability |

### (c) Derived / Endogenous Quantities

| Quantity | Expression | Target |
|----------|-----------|--------|
| Fossilisation threshold | δ* | Function of (a, γ, τ, σ²) — to be derived analytically from law of motion stability condition |
| Equilibrium transfer share | Ω_t | Endogenous — function of distribution and δ |
| Intergenerational elasticity (model) | IGE_model | Compare to data IGE (0.4–0.6 from Davis & Mazumder 2026, or rank-rank ~0.34 from Chetty QJE) |

---

## SECTION 4 — DATA SPECIFICATION


### (a) CSES Module 5 — Variable Coding

| Variable | Code | Values | Use |
|----------|------|--------|-----|
| Education | E2003 | 1–8 (ISCED levels); 9/96–99 = missing | Independent variable: education level |
| Voted | E3001 | 1 = voted current election; 2 = did not vote; 3 = not eligible; 4 = don't recall; 7/8/9 = missing | Dependent variable: turnout (use 1 vs 2 only) |
| Country | E1006_NAM | Text (45 countries) | Grouping variable |
| OECD | E1006_OECD | 0/1 | Filter for OECD sample |

#### CSES Education → Human Capital Mapping (RESOLVED)

**Primary mapping: Option (a) — Years of Schooling**

Convert CSES E2003 (8 ISCED levels) to approximate years of completed schooling:

| E2003 Code | ISCED Level Description | Mapped Years of Schooling |
|------------|------------------------|--------------------------|
| 1 | None / Early childhood | 0 |
| 2 | Incomplete primary | 3 |
| 3 | Primary completed | 6 |
| 4 | Incomplete secondary | 9 |
| 5 | Secondary completed | 12 |
| 6 | Post-secondary trade/vocational | 14 |
| 7 | University undergraduate degree | 16 |
| 8 | University graduate degree (Masters/PhD) | 20 |

**Mapping to model human capital h:**
- In the model, h is produced by education investment. Under the baseline calibration where a = 0.08 (Mincer return) and e = years of schooling:
  - h ∝ exp(0.08 × years) × h_parent^γ
  - A respondent with 16 years has exp(0.08×16) = exp(1.28) ≈ 3.6× the h of someone with 0 years (holding parental h constant)
- For the turnout regression: regress P(vote=1) on years of schooling (mapped). The coefficient β_educ then relates to δ via the model's participation cost structure.

**Fallback mapping: Option (b) — Earnings-weighted**
- If the years-of-schooling mapping produces implausible results (e.g., δ estimates unstable across specifications, or the implied education-turnout gradient is non-monotone), switch to:
  - Assign each ISCED level the country-specific mean earnings for that education group (from OECD Education at a Glance or EU-SILC)
  - Use log(earnings) as the proxy for log(h)
  - This is closer to the model's concept of h as "earning capacity"

**Never use:** Option (c) ordinal 1–8 as linear proxy (violates the model's continuous h interpretation).

### (b) Key Calibration Targets — Summary

| Target | Data Value | Source | Model Counterpart |
|--------|-----------|--------|-------------------|
| Education-turnout gradient (US) | +0.02 per year of education | Filer et al. (1993) | ∂P(vote)/∂(education) = function of δ, k₀, and h-distribution |
| Cross-country turnout → IEE explanatory power | R² = 0.27 | Rauh (2017) | Model cross-country simulation varying turnout weights |
| Cross-country turnout → Gini explanatory power | R² = 0.31 | Rauh (2017) | Same |
| National rank-rank slope (US) | 0.341 | Chetty et al. (2014 QJE) | Model steady-state IGE (note: rank-rank ≠ IGE) |
| Rank-rank slope trend | Flat (-0.0006/year) for cohorts 1971–1993 | Chetty et al. (2014 AER) | ⚠️ RECONCILED: IGE rises (Davis & Mazumder) while rank-rank is flat, because rising marginal inequality inflates IGE even with stable rank-rank. Model targets IGE, not rank-rank. |
| Compulsory voting counterfactual | −17% earnings persistence, −4% Gini | Rauh (2017) | Model counterfactual: set δ = 0 |
| **IGE (bias-corrected, older cohorts)** | **0.41** (SE ≈ 0.04) | **Davis & Mazumder (2026), NLS66, born 1948–53** | **Model steady-state IGE under LOW-δ or EARLY-period calibration** |
| **IGE (bias-corrected, younger cohorts)** | **0.58** (SE ≈ 0.03) | **Davis & Mazumder (2026), NLSY79, born 1961–64** | **Model steady-state IGE under HIGH-δ or LATE-period calibration — PRIMARY TARGET** |
| **IGE change** | **+0.17** (95% CI: [0.10, 0.23], p < 0.01) | **Davis & Mazumder (2026)** | **Model: difference in IGE between low-δ and high-δ regimes, or between t=0 and t=T along fossilisation path** |

---

## SECTION 5 — IDENTIFICATION STRATEGY

### (a) Which Parameters Need Identification?

| Parameter | Status | Identification Source |
|-----------|--------|---------------------|
| δ (turnout-bias exponent) | **KEY TARGET** | Education-turnout gradient: regress P(vote) on education in CSES/CPS, map coefficient to model |
| k₀ (cost constant) | Secondary | Match overall turnout level (~55–60% in US) |
| γ (intergenerational persistence) | External | Davis & Mazumder (2026): bias-corrected IGE = 0.41 (early) → 0.58 (late). Set γ < total IGE since political channel adds persistence. Baseline γ = 0.45; robustness [0.30, 0.60]. |
| a (investment elasticity) | External | Mincer returns ≈ 0.08/year (Card 1999). With e in years: a = 0.08 directly. |
| σ² (shock variance) | External | Residual log-earnings variance ≈ 0.30 (Heathcote et al. 2010) |

### (b) Mapping Data to Model

The key identification challenge is mapping the reduced-form education-turnout gradient to the structural parameter δ:

- **In the model:** P(vote | h) ∝ 1 − K(h)/B = 1 − k₀·h^{-δ}/B → ∂P/∂log(h) = δ·k₀·h^{-δ}/B
- **In the data:** Regress voted (0/1) on education level (or years of schooling) → get coefficient β_educ
- **Mapping:** Need to relate "education level" to "human capital h" and "β_educ" to δ
- **Challenge:** The mapping is not one-to-one without further assumptions on the h-distribution and k₀. This is a potential weak identification issue.

### (c) Potential Identification Problems

1. **δ and k₀ are not separately identified** from the turnout gradient alone → need a second moment (e.g., turnout level) to pin down k₀.
2. **Education ≠ human capital**: CSES measures education in discrete ISCED levels, but model h is continuous. Need to map education levels to h-values (e.g., via Mincer earnings regressions).
3. **Partial equilibrium vs. general equilibrium**: The education-turnout gradient in data reflects all factors, not just the participation cost mechanism. Need to argue for exclusion of other channels.
4. **IGE vs. rank-rank slope — RESOLVED**: Chetty (2014 AER) shows rank-rank is STABLE at ~0.30. Davis & Mazumder (2026) shows bias-corrected IGE ROSE from 0.41 to 0.58. These are consistent: IGE = rank-rank slope × (SD of child log-income / SD of parent log-income). Rising inequality inflates the SD ratio, so IGE rises even with stable rank-rank. The model's natural output is IGE (log-linear), so target Davis & Mazumder IGE directly.

---

## SECTION 6 — ESTIMATION / CALIBRATION PROCEDURE

### Step-by-Step Calibration Plan

**Step 1: External calibration of (a, γ, τ, σ², β, A, w) — NOW RESOLVED**
- Set γ = 0.45 (baseline). Rationale: Davis & Mazumder (2026) total IGE = 0.58 for recent cohorts. But γ captures ONLY direct parental persistence; the political feedback channel (δ) adds additional persistence. So γ < total IGE. Robustness: γ ∈ {0.30, 0.40, 0.45, 0.50, 0.60}.
- Set a = 0.08 (Mincer return per year of schooling, Card 1999). Variable e measured in years of schooling.
- Set τ = 0.25 (US effective labour tax rate, OECD 2023).
- Set σ² = 0.30 (residual log-earnings variance, Heathcote et al. 2010). Robustness: {0.20, 0.30, 0.40}.
- Set β = 0.294 (annual ρ = 0.96 compounded over 30-year generation, standard OLG practice).
- Set A = 1, w = 1 (normalisation — does not affect δ* or relative dynamics).

**Step 2: Derive δ* analytically**
- From the law of motion for cross-sectional variance of log h, derive the threshold δ* above which variance explodes (fossilisation)
- δ* = f(a, γ, τ, σ²) — this is a key theoretical contribution

**Step 3: Calibrate δ from CSES Module 5 data**
- Restrict to OECD countries, filter E3001 ∈ {1, 2}, E2003 ∈ {1–8}
- **Map E2003 to years of schooling** using Option (a): {1→0, 2→3, 3→6, 4→9, 5→12, 6→14, 7→16, 8→20}
- Run country-by-country logit: P(voted=1) = Λ(α + β_educ × years_of_schooling + controls)
- Compute average β_educ across OECD (and US specifically)
- Map β_educ to δ: In the model, ∂P(vote)/∂(log h) ≈ δ × k₀ × h^{−δ} / B. Under log-normal h with mean μ_h and variance σ²_h, and with a = 0.08 mapping years→log(h): β_educ(data) ≈ a × δ × [average marginal effect of log(h) on turnout]. Solve for δ.
- **Fallback to Option (b):** If the years-of-schooling logit produces implausible δ (e.g., δ < 0, or δ extremely sensitive to dropping one ISCED level), switch to earnings-weighted education measure using OECD Education at a Glance relative earnings by education level.

**Step 4: Calibrate k₀**
- Given δ from Step 3, choose k₀ to match US average turnout (~55–60%)

**Step 5: Simulate and check δ > δ***
- If δ > δ*: fossilisation is quantitatively plausible → success
- If δ < δ*: mechanism is too weak → report negative result

**Step 6: Generate model moments and compare to data**
- Compute model-implied IGE under calibrated parameters
- **Primary target:** Davis & Mazumder (2026) bias-corrected IGE = 0.58 for recent cohorts (born 1961–64). Model should produce IGE ≈ 0.58 in the fossilised steady state.
- **Secondary target:** Model should also produce IGE ≈ 0.41 in a "pre-fossilisation" state (e.g., with δ = 0 or early-period distribution).
- Compare rank-rank implications to Chetty (2014 QJE) = 0.341 (noting the IGE ≠ rank-rank distinction).
- Compute model-implied Great Gatsby Curve across OECD (vary δ or turnout structure)
- Compare to Rauh (2017) R² = 0.27 for IEE

**Step 7: Robustness**
- Vary γ ∈ {0.3, 0.4, 0.5, 0.6}
- Re-derive δ* for each γ
- Check whether δ > δ* is robust

---

## SECTION 7 — MODEL LIMITATIONS AND OMISSIONS


| Omission | Justification | Potential Impact |
|----------|---------------|-----------------|
| Two-period life only (no retirement, no childhood) | Tractability; focus on intergenerational link | May miss life-cycle turnout patterns |
| No physical capital or savings | Focus on human capital channel | Misses wealth-turnout link independent of education |
| Single instrument (education investment) | Isolate the HC-turnout mechanism | Real decisions are multi-dimensional |
| No general equilibrium in wages | w is exogenous | In GE, h-accumulation would affect w, dampening or amplifying the mechanism |
| No endogenous fertility | Focus on inequality within cohorts | Differential fertility could amplify or dampen |
| i.i.d. shocks only (no persistent shocks) | Tractability | May overstate speed of convergence absent political feedback |
| Log utility | Tractability | IES = 1; alternative specifications are robustness checks |
| No spatial heterogeneity | National-level calibration | Chetty QJE shows substantial CZ variation |

---

## SECTION 8 — CRITICAL ISSUES AND TENSIONS

### ✅ Issue 1: IGE vs. Rank-Rank Slope — RESOLVED

**The paper claims IGE rose from ~0.4 to ~0.6.** This is now confirmed:
- Davis & Mazumder (2026): Bias-corrected IGE = **0.41** (1948–53 cohorts) → **0.58** (1961–64 cohorts). Change = +0.17, p < 0.01.
- Chetty et al. (2014 AER): Rank-rank slopes are **stable** at ~0.30 for cohorts 1971–1993.
- **Reconciliation:** IGE = rank-rank × (σ_child / σ_parent). Rising cross-sectional inequality (σ_child / σ_parent ↑) inflates the IGE even with stable rank-rank. The Political Fossilisation model naturally produces IGE (log-linear elasticity), not rank-rank, so it should target **Davis & Mazumder IGE = 0.58** as the "fossilised" equilibrium.
- **Calibration implication:** The model should generate IGE ≈ 0.41 in a "pre-fossilisation" steady state (lower effective δ due to less entrenched turnout inequality) and IGE ≈ 0.58 in the "fossilised" steady state (current US with full turnout-bias feedback).

### ✅ Issue 2: Researcher Decisions Needed — RESOLVED

| # | Decision | Resolution |
|---|----------|------------|
| 1 | Primary mobility target | Davis & Mazumder (2026) IGE = 0.58 (fossilised state). Secondary: IGE = 0.41 (pre-fossilisation). |
| 2 | IGE-vs-rank-rank tension | RECONCILED. IGE rises due to widening marginal inequality; rank-rank stability reflects unchanged ordinal positions. Model naturally targets IGE. |
| 3 | Cross-country scope | Target both US (primary) and OECD. Use Rauh (2017) framework with updated CSES data. |
| 4 | Normalisation choices | A = 1, w = 1 (normalisation). Does not affect δ* or relative dynamics. |

---

## SECTION 9 — QUICK REFERENCE: DATA EXTRACTED FROM CITED PAPERS

### Davis & Mazumder (2026) — Key Numbers
- **Bias-corrected IGE (older cohorts, born 1948–53):** 0.41
- **Bias-corrected IGE (younger cohorts, born 1961–64):** 0.58
- **Uncorrected IGE:** 0.28 (older) → 0.45 (younger)
- **Change:** +0.17 (uncorrected), SE = 0.03, p < 0.01, 95% CI [0.10, 0.23]
- **Rank-rank slope:** Rose from 0.25 to 0.36
- **By gender — Sons:** IGE 0.19 → 0.42 (change +0.23, p < 0.01) — primary driver
- **By gender — Daughters:** IGE 0.34 → 0.47 (change +0.13, p = 0.01)
- **Data:** NLS66 (born 1948–53, N = 2,454) + NLSY79 (born 1961–64, N = 3,907)
- **Parent income:** Measured when child aged 14–18
- **Child income:** Sons at age 29; daughters at age 41
- **Bias correction:** Mazumder (2005) reliability ratios (inflates estimates by 29–46%)
- **Cross-cohort comparison remains unbiased** even without correction (same bias structure across cohorts)
- **Convergence time:** 3 generations (older cohorts) → 5 generations (younger cohorts) to within 10% of mean
- **Temporal variation comparable to geographic variation** (Chetty 2014 QJE): shift = 8th → 60th percentile city

### Rauh (2017) — Key Numbers
- Voter turnout patterns explain **27% of cross-country IEE variation** (R² from OLS of data moments on model moments)
- Voter turnout patterns explain **31% of cross-country Gini variation**
- **US excluded** from cross-country regression (calibrated to US)
- Compulsory voting counterfactual: **−17% earnings persistence**, **−4% Gini**
- US voter turnout by age/education from **2006 CPS**
- European turnout from **2010 European Social Survey**
- Gini from OECD (2013a), IEE from Corak (2013a)

### Chetty et al. (2014 QJE) — Key Numbers
- National rank-rank slope: **0.341** (10 percentile increase in parent rank → 3.41 percentile increase in child rank)
- Relationship is **almost perfectly linear**
- Cross-CZ range: **0.264** (Salt Lake City) to **0.397** (Charlotte)
- SD of absolute upward mobility (π_{25,c}) across CZs: **5.68**
- Birth cohorts: **1980–1982**; child income measured 2011–2012 (age ~30)

### Chetty et al. (2014 AER) — Key Numbers
- Rank-rank slopes: **STABLE** across cohorts 1971–1993
- 1971–74 cohorts: 0.299; 1975–78: 0.291; 1979–82: 0.313
- Consolidated trend: **−0.0006/year** (95% CI includes zero)
- **No evidence** rank-rank slopes rose from 0.4 to 0.6
- College attendance gap (bottom vs top quintile): stable at ~74.5%
- Key implication: Rising inequality amplifies *consequences* of birth lottery, but relative mobility (ranks) unchanged

### Filer et al. (1993) — Key Numbers
- **Education coefficient on turnout: 0.095** (t = 16.51) → +0.02 turnout per year of education
- Relative income effect: nonlinear (U-shaped spline), breakpoint at −1.5 SD
- Below breakpoint: FAMINC1 = −0.059 (t = −3.56)
- Above breakpoint: FAMINC2 = +0.097 (t = 11.98)
- Data: US counties (N = 3,100), pooled elections 1948/1960/1968/1980
- Poll tax reduces turnout by ~0.15; homeownership raises it by 0.21–0.26

### Larcinese (2007) — Qualitative Summary
- Education is the **strongest predictor** of voter turnout across specifications
- **No specific coefficient reported** in this paper that directly maps to K(h) = k₀·h^{-δ}
- Theoretical argument: education reduces information costs → higher participation
- Cites Wolfinger & Rosenstone (1980) for US evidence

### CSES Module 5 — Data Summary
- **114,714 respondents** across **45 countries**
- Education (E2003): 8 ISCED levels (1 = none/early childhood → 8 = doctoral/equivalent)
- Voted (E3001): 1 = voted (23,791), 2 = did not (46,904), 3 = not eligible (28,897), 4 = don't recall (13,770)
- Usable sample (voted = 1 or 2): ~70,695 respondents
- OECD countries available: Australia, Austria, Belgium, Canada, Chile, Czechia, Denmark, Finland, France, Germany, Great Britain, Greece, Hungary, Iceland, Ireland, Israel, Italy, Japan, Latvia, Lithuania, Mexico, Netherlands, New Zealand, Norway, Poland, Portugal, Republic of Korea, Slovakia, Sweden, Switzerland, Turkey, United States

---