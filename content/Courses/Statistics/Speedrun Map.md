---
title: Speedrun Map (Statistics)
course: Statistics
type: speedrun-map
publish: true
tags:
  - statistics
  - speedrun
  - mastery-map
  - eksamen
---

# Speedrun Map: Statistics

Kursus 02402 Statistik (Polyteknisk grundlag) eller 02403 Introduktion til matematisk statistik, 5 ECTS; de to kurser har samme kursusindhold. Kursusindholdet i kursusbasen: grafisk og tabellarisk vurdering af data (empiriske fordelinger, histogram, normal-plot, boxplot), modelformulering og modelkontrol, Poisson-, binomial-, eksponential- og normalfordelingen, estimation, test og konfidensintervaller for middelværdier, varianser og andele, regression, variansanalyse, kontingenstabeller, estimationsteori og simuleringsbaserede metoder.

Rækkefølge gennem sandsynlighed og statistik: beskriv data, lær sandsynlighedsreglerne og de vigtige fordelinger, og brug dem så til at slutte fra stikprøve til population (konfidensintervaller og test). Inferensdelen hviler på normalfordelingen og den centrale grænseværdisætning.

Se også [[Courses/Statistics/Begreber|Begreber]], [[Flashcards/Statistics Flashcards|flashcards]] og [[Self-Tests/Statistics Test|selvtesten]].

★ = video fra kanalen "Computer Engineering Jitty" (engelsk).

## Oversigt

| # | Emne |
| --- | ------ |
| 1 | Beskrivende statistik |
| 2 | Sandsynlighedsregning |
| 3 | Stokastiske variable og forventning |
| 4 | Binomial-, Poisson- og eksponentialfordelingen |
| 5 | Normalfordelingen |
| 6 | Stikprøvefordeling og CLT |
| 7 | Konfidensintervaller |
| 8 | Hypotesetest |
| 9 | Regression og korrelation |
| 10 | Chi-i-anden og ANOVA |
| 11 | Estimation, likelihood og bootstrap |

## Lærebog
Referencebog: gratis [OpenStax Introductory Statistics 2e](https://openstax.org/books/introductory-statistics-2e/pages/2-introduction); kapitelnumre er derfra.

Supplement: [Khan Academy Statistics and Probability](https://www.khanacademy.org/math/statistics-probability), [MIT OCW 18.05](https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/), [LibreTexts Statistics](https://stats.libretexts.org). StatQuest bruges til intuition og Organic Chemistry Tutor til regnemetoden.

## 1. Beskrivende statistik

### Mål for midte og spredning

**Skal kunne:**
- **Middelværdi, median, typetal** og hvornår hver bruges
- **Varians og spredning**: stikprøve s² (n−1) vs. population σ² (N)
- **Kvartiler, percentiler, IQR** og outliers
- Se [[Courses/Statistics/Begreber|Begreber]]

**Ressourcer:**
- [StatQuest: middelværdi, varians, standardafvigelse](https://www.youtube.com/watch?v=SzZ6GpcfoQY)
- [The Organic Chemistry Tutor: middelværdi, median, typetal](https://www.youtube.com/watch?v=A1mQ9kD-i9I)
- [The Organic Chemistry Tutor: spredningsformler (stikprøve og population)](https://www.youtube.com/watch?v=Uk98hiMQgN0)
- [StatQuest: kvantiler og percentiler](https://www.youtube.com/watch?v=IFKQLDmRK0Y)
- [OpenStax kap. 2 (Descriptive Statistics)](https://openstax.org/books/introductory-statistics-2e/pages/2-introduction)

### Visualisering

**Skal kunne:**
- **Histogram** (form: symmetrisk, skæv)
- **Boxplot** og femtalsresumé
- Skævhed og outliers' effekt på middelværdi vs. median
- **qq-normal-plot**: ordnede observationer mod normalfordelingens kvantiler; punkter tæt på en ret linje tyder på normalfordelte data (modelkontrol)

**Ressourcer:**
- [StatQuest: histogrammer](https://www.youtube.com/watch?v=qBigTkBLU6g)
- [StatQuest: boxplot](https://www.youtube.com/watch?v=fHLhBnmwUM0)
- [Khan Academy: tolk et histogram](https://www.youtube.com/watch?v=c02vjunQsJM)

## 2. Sandsynlighedsregning

### Regler og betinget sandsynlighed

**Skal kunne:**
- **Udfaldsrum, hændelser**, komplement
- **Additionsregel** P(A∪B) = P(A)+P(B)−P(A∩B)
- **Multiplikationsregel** og **uafhængighed** P(A∩B)=P(A)P(B)
- **Betinget sandsynlighed** P(A|B) = P(A∩B)/P(B)

**Ressourcer:**
- [The Organic Chemistry Tutor: sandsynlighed, grundoversigt og træer](https://www.youtube.com/watch?v=SkidyDQuupA)
- [The Organic Chemistry Tutor: gange-/lægge-regel](https://www.youtube.com/watch?v=94AmzeR9n2w)
- [Khan Academy: betinget sandsynlighed](https://www.youtube.com/watch?v=6xPkG2pA-TU)
- [OpenStax kap. 3 (Probability Topics)](https://openstax.org/books/introductory-statistics-2e/pages/3-introduction)

### Bayes' sætning og kombinatorik

**Skal kunne:**
- **Total sandsynlighed** og **Bayes' sætning** P(A|B)=P(B|A)P(A)/P(B)
- **Permutationer og kombinationer** (n!, nPr, nCr) - se [[Reference/Formelsamling/Sandsynlighed og statistik|formelsamling]]
- Typisk opgave: test for sygdom/falsk positiv

**Ressourcer:**
- [StatQuest: Bayes' sætning](https://www.youtube.com/watch?v=9wCnvr7Xw4E)
- [3Blue1Brown: Bayes, geometrisk intuition](https://www.youtube.com/watch?v=HZGCoVF3YvM)
- [The Organic Chemistry Tutor: marginal, simultan, betinget](https://www.youtube.com/watch?v=bddckR734aM)

## 3. Stokastiske variable og forventning

### Diskrete stokastiske variable

**Skal kunne:**
- **Stokastisk variabel** og sandsynlighedsfunktion p(x)
- **Middelværdi E[X] = Σ x·p(x)**
- **Varians Var(X) = E[X²] − (E[X])²**
- Regneregler: E[aX+b], Var(aX+b)=a²Var(X)

**Ressourcer:**
- [The Organic Chemistry Tutor: forventet værdi](https://www.youtube.com/watch?v=b6VK2VPMXNI)
- [Khan Academy: middelværdi af diskret variabel](https://www.youtube.com/watch?v=qafPcWNUiM8)
- [OpenStax kap. 4 (Discrete Random Variables)](https://openstax.org/books/introductory-statistics-2e/pages/4-introduction)

### Kontinuerte variable og fordelingsfunktion

**Skal kunne:**
- **Tæthedsfunktion f(x)** og P(a<X<b) = ∫f
- **Fordelingsfunktion F(x)** og kvantiler
- E[X] = ∫x f(x)dx; Var tilsvarende (kræver [[Reference/Formelsamling/Integralregning|integralregning]])
- **Sandsynlighed vs. likelihood**

**Ressourcer:**
- [StatQuest: hovedidéen i fordelinger](https://www.youtube.com/watch?v=oI3hZJqXJuc)
- [StatQuest: sandsynlighed er ikke likelihood](https://www.youtube.com/watch?v=pYxNSUDSFH4)
- [OpenStax kap. 5 (Continuous Random Variables)](https://openstax.org/books/introductory-statistics-2e/pages/5-introduction)

## 4. Binomial-, Poisson- og eksponentialfordelingen

### Binomialfordelingen

**Skal kunne:**
- **Bernoulli-forsøg** og 4 binomial-betingelser
- **P(X=k) = C(n,k) pᵏ (1−p)ⁿ⁻ᵏ**
- **E[X]=np, Var(X)=np(1−p)**
- Kumulativ sandsynlighed (≤, ≥)

**Ressourcer:**
- [The Organic Chemistry Tutor: binomial: sandsynlighed, middelværdi, spredning](https://www.youtube.com/watch?v=3PWKQiLK41M)
- [StatQuest: binomial og binomialtest](https://www.youtube.com/watch?v=J8jNoF-K8E8)
- [The Organic Chemistry Tutor: fordelingsformler](https://www.youtube.com/watch?v=KMLR_lOnVmI)

### Poisson-fordelingen
**Skal kunne:**
- **P(X=k) = λᵏe⁻λ/k!**; E = Var = λ
- Hvornår Poisson: tællinger pr. tidsenhed
- Poisson som approksimation til binomial (stor n, lille p)

**Ressourcer:**
- [The Organic Chemistry Tutor: intro til Poisson](https://www.youtube.com/watch?v=m0o-585xwW0)
- [OpenStax kap. 4 (Poisson-afsnittet)](https://openstax.org/books/introductory-statistics-2e/pages/4-introduction)

### Eksponentialfordelingen
**Skal kunne:**
- **Tæthed** f(x) = λe^(−λx) for x ≥ 0; fordelingsfunktion F(x) = 1 − e^(−λx)
- **E[X] = 1/λ, Var(X) = 1/λ²**
- Ventetid mellem hændelser i en Poisson-proces med rate λ
- **Hukommelsesløshed**: P(X > s + t | X > s) = P(X > t)

## 5. Normalfordelingen

### Normalfordelingen og standardisering

**Skal kunne:**
- **N(μ, σ²)**, klokkeformen, 68-95-99,7-reglen
- **z-score z = (x−μ)/σ** og slå op i tabel/Φ
- Find kvantiler (omvendt opslag)
- Normaltilnærmelse til binomial (n·p ≥ 5 og n·(1−p) ≥ 5)

**Ressourcer:**
- [StatQuest: normalfordelingen](https://www.youtube.com/watch?v=rzFX5NWojp0)
- [The Organic Chemistry Tutor: normalfordeling og sandsynlighedsopgaver](https://www.youtube.com/watch?v=gHBL5Zau3NE)
- [The Organic Chemistry Tutor: z-tabel og empirisk regel](https://www.youtube.com/watch?v=CjF_yQ2N638)
- [OpenStax kap. 6 (The Normal Distribution)](https://openstax.org/books/introductory-statistics-2e/pages/6-introduction)

## 6. Stikprøvefordeling og CLT

### Stikprøvegennemsnit og den centrale grænseværdisætning

**Skal kunne:**
- **Stikprøvefordeling** af X̄: E[X̄]=μ, SD = σ/√n (standardfejl)
- **CLT**: X̄ er omtrent normal for stor n, uanset fordeling
- **Standardfejl vs. standardafvigelse**
- Brug CLT til P(X̄ < a)

**Ressourcer:**
- [StatQuest: CLT](https://www.youtube.com/watch?v=YAlJCEDH2uY)
- [StatQuest: standardafvigelse vs. standardfejl](https://www.youtube.com/watch?v=A82brFpdr9g)
- [3Blue1Brown: CLT med intuition og beviside](https://www.youtube.com/watch?v=zeJD6dqJ5lo)
- [The Organic Chemistry Tutor: CLT, stikprøvefordeling, opgaver](https://www.youtube.com/watch?v=4YLtvNeRIrg)
- [OpenStax kap. 7 (The Central Limit Theorem)](https://openstax.org/books/introductory-statistics-2e/pages/7-introduction)

## 7. Konfidensintervaller

### Interval for middelværdi og andel

**Skal kunne:**
- **Konfidensinterval** x̄ ± z·σ/√n, og **t-interval** når σ er ukendt: x̄ ± t·s/√n
- **Fejlmargin** og hvordan den afhænger af n og niveau
- **Andel**: p̂ ± z√(p̂(1−p̂)/n)
- Korrekt fortolkning (ikke "95 % sandsynlighed for μ")
- Find nødvendig stikprøvestørrelse

**Ressourcer:**
- [StatQuest: konfidensintervaller](https://www.youtube.com/watch?v=TqOeMYtOc1w)
- [The Organic Chemistry Tutor: z-score, interval, fejlmargin](https://www.youtube.com/watch?v=DT-fPG0Hff8)
- [The Organic Chemistry Tutor: interval for andel](https://www.youtube.com/watch?v=_aQTgv_OOSU)
- [OpenStax kap. 8 (Confidence Intervals)](https://openstax.org/books/introductory-statistics-2e/pages/8-introduction)

## 8. Hypotesetest

### Logikken: H₀, H₁, p-værdi og fejltyper

**Skal kunne:**
- **H₀ og H₁**, ensidet vs. tosidet
- **Signifikansniveau α**, **p-værdi** og beslutningsregel (forkast hvis p<α)
- **Type I og II fejl, styrke (power)**
- Kritisk værdi vs. p-værdi-metode

**Ressourcer:**
- [StatQuest: H₀ og hypotesetest](https://www.youtube.com/watch?v=0oc49DyA3hU)
- [StatQuest: p-værdier fortolket](https://www.youtube.com/watch?v=vemZtEM63GY)
- [StatQuest: ensidet/tosidet p-værdi](https://www.youtube.com/watch?v=bsZGt-caXO4)
- [The Organic Chemistry Tutor: type I og II fejl](https://www.youtube.com/watch?v=9yQm9F2_yIk)
- [StatQuest: statistisk styrke](https://www.youtube.com/watch?v=Rsc5znwR5FA)
- [OpenStax kap. 9 (Hypothesis Testing with One Sample)](https://openstax.org/books/introductory-statistics-2e/pages/9-introduction)

### z-test, t-test og to stikprøver

**Skal kunne:**
- **Test af middelværdi**: z når σ kendt, ellers **t-test**, df = n−1
- **To-stikprøve t-test** og parret t-test
- **Test af andel**
- Fortolk: "der er (ikke) evidens for ..."

**Ressourcer:**
- [The Organic Chemistry Tutor: z- og t-test, ensidet/tosidet](https://www.youtube.com/watch?v=zJ8e_wAWUzE)
- [The Organic Chemistry Tutor: p-værdi-metoden](https://www.youtube.com/watch?v=8Aw45HN5lnA)
- [StatQuest: hvilken t-test skal jeg bruge](https://www.youtube.com/watch?v=nnBJeb_I-q8)
- [OpenStax kap. 10 (Hypothesis Testing with Two Samples)](https://openstax.org/books/introductory-statistics-2e/pages/10-introduction)

## 9. Regression og korrelation

### Korrelation og lineær regression

**Skal kunne:**
- **Pearson-korrelation r** og fortolkning (ikke kausalitet)
- **Mindste kvadraters linje** ŷ = b₀ + b₁x, b₁ = r·s_y/s_x
- **R²** (forklaret varians) og **residualer**
- Test af hældning H₀: β₁=0 og interval for β₁
- **Multipel lineær regression** y = β₀ + β₁x₁ + … + β_px_p + ε; matrixform y = Xβ + ε med estimat β̂ = (XᵀX)⁻¹Xᵀy
- Modelkontrol med residualplot og qq-plot af residualerne

**Ressourcer:**
- [StatQuest: Pearson-korrelation](https://www.youtube.com/watch?v=xZ_z8KWkhXE)
- [StatQuest: lineær regression](https://www.youtube.com/watch?v=7ArmBVF2dCs)
- [StatQuest: R²](https://www.youtube.com/watch?v=bMccdk8EdGo)
- [The Organic Chemistry Tutor: mindste kvadraters linje](https://www.youtube.com/watch?v=P8hT5nDai6A)
- [OpenStax kap. 12 (Linear Regression and Correlation)](https://openstax.org/books/introductory-statistics-2e/pages/12-introduction)

## 10. Chi-i-anden og ANOVA

### Chi-i-anden-tests og variansanalyse

**Skal kunne:**
- **Goodness-of-fit** og **uafhængighedstest**: χ² = Σ(O−E)²/E
- Forventede antal E = række·søjle/total; df
- **Envejs-ANOVA**: F = MS_mellem/MS_inden
- **Tovejs-ANOVA**: opdel variationen i to faktorer og residual, SST = SS(A) + SS(B) + SSE, med en F-test for hver faktor
- **Kontingenstabeller** og test af andele i flere grupper

**Ressourcer:**
- [The Organic Chemistry Tutor: chi-i-anden test](https://www.youtube.com/watch?v=HKDqlYSLt68)
- [Khan Academy: ANOVA, sum af kvadrater](https://www.youtube.com/watch?v=EFdlFoHI_0I)
- [StatQuest: t-test og ANOVA som lineære modeller](https://www.youtube.com/watch?v=R7xd624pR1A)
- [OpenStax kap. 11 (The Chi-Square Distribution)](https://openstax.org/books/introductory-statistics-2e/pages/11-introduction)
- [OpenStax kap. 13 (F Distribution and One-Way ANOVA)](https://openstax.org/books/introductory-statistics-2e/pages/13-introduction)

## 11. Estimation, likelihood og bootstrap

### Estimatorer og simulation

**Skal kunne:**
- **Maximum likelihood**: maksimér L(θ) eller log-likelihood
- **Biased vs. unbiased** (n−1 i s²)
- **Konfidensinterval for varians**: (n−1)s²/σ² følger en χ²-fordeling med n−1 frihedsgrader
- **Bootstrap**: gensample for at estimere usikkerhed/p-værdi

**Ressourcer:**
- [StatQuest: maximum likelihood](https://www.youtube.com/watch?v=XepXtl9YKwc)
- [StatQuest: bootstrap, hovedidéer](https://www.youtube.com/watch?v=Xz0x-8-cgaQ)
- [StatQuest: bootstrap-p-værdier](https://www.youtube.com/watch?v=N4ZQQqyIf6k)

## Links
- [[Statistics]]
- [[Courses/Statistics/Begreber|Begreber]]
- [[Formelsamling/Statistik|Formelsamling Statistik]]
- [[Reference/Formelsamling/Sandsynlighed og statistik|Sandsynlighed og statistik]]
- [[Study-Roadmap|Studieoversigt]]
- [[Exam-Prep|Eksamensforberedelse]]
