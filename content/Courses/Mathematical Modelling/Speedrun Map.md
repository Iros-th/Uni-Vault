---
publish: true
title: Speedrun Map (Mathematical Modelling)
course: Mathematical Modelling
type: speedrun-map
tags:
  - mathematical-modelling
  - speedrun
  - studieplan
---

# Speedrun Map: Mathematical Modelling

Kursus 02526 Matematisk modellering, 5 ECTS, januar. Kurset er casebaseret; metoderne ligger typisk inden for diskret matematik, billedanalyse, differentialligninger, materialelære, operationsanalyse og scientific computing.

Emnerne står i den rækkefølge, der bærer mest først. Se [[Mathematical Modelling|kursusforsiden]], [[Courses/Mathematical Modelling/Begreber|Begreber]] og [[Self-Tests/Mathematical Modelling Test|selvtesten]].

Begreber nævner: model, antagelse, variabel og parameter, dimensionsanalyse, differentialligningsmodeller, diskrete modeller, optimeringsmodeller, validering og sensitivitetsanalyse. Rækkefølgen og underemnerne nedenfor følger dem.

★ = video fra kanalen [Computer Engineering Jitty](https://www.youtube.com/@compengineerjitty), som har en differentialligningsserie.

## Oversigt

| # | Emne |
| --- | ------ |
| 1 | Modelleringsprocessen |
| 2 | Enheder og dimensionsanalyse |
| 3 | Differentialligningsmodeller |
| 4 | Diskrete modeller |
| 5 | Optimeringsmodeller |
| 6 | Datafit og validering |
| 7 | Sensitivitetsanalyse |

## 1. Modelleringsprocessen

### 1.1 Hvad er en model (ca. 1 t)
- **Model:** forenklet matematisk beskrivelse af en situation, lavet for at besvare ét konkret spørgsmål.
- **Antagelse:** bevidst forenkling; gode modeller siger deres antagelser højt.
- **Variabel og parameter:** variable ændrer sig i modellen, parametre er faste tal der tuner den.

**Ressourcer:** [Jason Bramburger: Welcome, Math Modelling](https://www.youtube.com/watch?v=22E2hkNWxbs) · ★ Jitty: ingen modelleringsvideo fundet.

### 1.2 De fem trin (ca. 2 t)
- **Trin:** formulér spørgsmål, opstil model, løs, fortolk, valider/forbedr.
- **Typisk opgave:** få en tekstopgave og skriv trin 1 og 2 (spørgsmål og antagelser) før du regner.
- **Iteration:** en fejlslagen validering sender dig tilbage til antagelserne.

**Ressourcer:** [Jason Bramburger: The Five Step Method, Lecture 1](https://www.youtube.com/watch?v=zw9Y4t-Nh3E)

### Mastery checklist: modelleringsprocessen

---

## 2. Enheder og dimensionsanalyse

### 2.1 Enhedstjek som fejlsøgning (ca. 1 t)
- **Regel:** begge sider af en ligning har samme enhed; man lægger ikke meter og sekunder sammen.
- **Typisk opgave:** find ud af hvilken enhed en parameter har ud fra modellen.
- **Test:** hurtigt sanity-check af en formel du ikke stoler på.

**Ressourcer:** [Jason Bramburger: Units and Nondimensionalization, Lecture 2](https://www.youtube.com/watch?v=VrVhaulePjE)

### 2.2 Dimensionsløse variable og skalering (ca. 2 t)
- **Idé:** skalér variable så ligningen får færre parametre.
- **Buckingham Pi:** antal dimensionsløse grupper $=$ antal variable minus antal grundenheder.
- **Typisk opgave:** gør en logistisk ligning dimensionsløs.

**Ressourcer:** [Albert Hung: Buckingham Pi Dimensional Analysis](https://www.youtube.com/watch?v=eRzyXg5tWzY) · [Jason Bramburger: Units and Nondimensionalization](https://www.youtube.com/watch?v=VrVhaulePjE)

### Mastery checklist: dimensionsanalyse

---

## 3. Differentialligningsmodeller

### 3.1 Vækst og henfald (ca. 1,5 t)
- **Eksponentiel vækst:** $y'=ky$, løsning $y=y_0e^{kt}$.
- **Logistisk vækst:** $y'=ry(1-y/K)$ med bærekapacitet $K$.
- **Typisk opgave:** opstil og løs en vækst- eller afkølingsmodel ud fra tekst.

**Ressourcer:** [★ Jitty: Intro to Differential Equations, ODE vs. PDE, Linear vs. Non-Linear, Order](https://www.youtube.com/watch?v=MjLPJhOyBGU) · [★ Jitty: What Even is the Solution to a Differential Equation?](https://www.youtube.com/watch?v=HS77_niA_Q4) · [blackpenredpen: Logistic Differential Equation](https://www.youtube.com/watch?v=TuQnl4RMnDk) · [Dr. Trefor Bazett: The Logistic Growth Differential Equation](https://www.youtube.com/watch?v=aP4YXOo-Uko)

### 3.2 Løsningsmetoder: separable og lineære 1. ordens (ca. 2 t)
- **Separable:** $y'=f(x)g(y)$, skil og integrér.
- **Lineære 1. orden:** integrerende faktor.
- **Startbetingelse** fastlægger konstanten.

**Ressourcer:** [★ Jitty: Introduction to Separable Differential Equations](https://www.youtube.com/watch?v=O_fexkwNOU8) · [★ Jitty: Integrating Factor Technique](https://www.youtube.com/watch?v=33u1lnIcabM) · [★ Jitty: Introduction to Initial Conditions](https://www.youtube.com/watch?v=RDDeaivON7E) · [Paul's Online Notes: Separable Equations](https://tutorial.math.lamar.edu/Classes/DE/Separable.aspx) · [Paul's Online Notes: Linear Equations](https://tutorial.math.lamar.edu/Classes/DE/Linear.aspx) · [Paul's Online Notes: Modeling with First Order DEs](https://tutorial.math.lamar.edu/Classes/DE/Modeling.aspx)

### 3.3 Retningsfelter, ligevægte og stabilitet (ca. 1,5 t)
- **Retningsfelt:** tegn hældningen i hvert punkt for at se løsningen kvalitativt.
- **Ligevægt:** $y'=0$; stabil eller ustabil efter fortegn af $y'$ omkring den.
- **Typisk opgave:** find ligevægte for en autonom ligning og afgør stabilitet uden at løse den.

**Ressourcer:** [★ Jitty: Introduction to Slope/Direction Fields](https://www.youtube.com/watch?v=Zd--UbuU1ok) · [Dr. Trefor Bazett: Autonomous Equations, Equilibrium Solutions, and Stability](https://www.youtube.com/watch?v=pZOmToxx-R8) · [Paul's Online Notes: Equilibrium Solutions](https://tutorial.math.lamar.edu/Classes/DE/EquilibriumSolutions.aspx)

### 3.4 Systemer: epidemi og rovdyr-bytte (ca. 2 t)
- **SIR-modellen:** $S'=-\beta SI,\ I'=\beta SI-\gamma I,\ R'=\gamma I$; basis-reproduktionstallet $R_0=\beta/\gamma$.
- **Lotka-Volterra:** to koblede ligninger der giver svingninger.
- **Typisk opgave:** opstil et system ud fra en tekst og find ligevægtene.

**Ressourcer:** [Dr. Trefor Bazett: The MATH of Pandemics, Intro to the SIR Model](https://www.youtube.com/watch?v=Qrp40ck3WpI) · [Mike Saint-Antoine: Predator-Prey Model (Lotka-Volterra)](https://www.youtube.com/watch?v=Tc05IbqTsFM) · [3Blue1Brown: Differential equations, a tourist's guide](https://www.youtube.com/watch?v=p_di4Zn4wz4) · [Jason Bramburger: Modelling Romeo and Juliet](https://www.youtube.com/watch?v=aQXLFXA-twI)

### 3.5 Numerisk løsning: Eulers metode (ca. 1 t)
- **Metode:** $y_{n+1}=y_n+h\,f(t_n,y_n)$.
- **Fejl:** mindre skridt $h$ giver mindre fejl; sammenlign med eksakt løsning.

**Ressourcer:** [blackpenredpen: Euler's Method](https://www.youtube.com/watch?v=Pm_JWX6DI1I) · [Khan Academy: Euler's method](https://www.youtube.com/watch?v=q87L9R9v274) · [Paul's Online Notes: Euler's Method](https://tutorial.math.lamar.edu/Classes/DE/EulersMethod.aspx)

### Mastery checklist: differentialligningsmodeller

---

## 4. Diskrete modeller

### 4.1 Differensligninger (ca. 2 t)
- **Rekursion:** $x_{n+1}=f(x_n)$, fx $x_{n+1}=rx_n$ eller den diskrete logistiske model.
- **Lukket formel** for lineære: $x_n=x_0r^n$.
- **Typisk opgave:** opstil og iterér en generationsmodel.

**Ressourcer:** [Jason Bramburger: Discrete-Time Dynamical Systems, Lecture 13](https://www.youtube.com/watch?v=wnYe8KK4qJg) · [Duane Nykamp: Exponential growth and decay in discrete dynamical systems](https://www.youtube.com/watch?v=rbvTlXW_4-g) · [★ Jitty: Python Part 18, Recursion](https://www.youtube.com/watch?v=XEhNGKCbnFg) (til at kode iterationen)

### 4.2 Faste punkter og stabilitet (ca. 2 t)
- **Fast punkt:** $x^*=f(x^*)$; stabilt hvis $|f'(x^*)|<1$.
- **Cobweb-diagram** til at se konvergens.
- **Sammenhæng til ODE:** diskret vs. kontinuert model af samme fænomen.

**Ressourcer:** [Jason Bramburger: Analysis of Discrete-Time Dynamical Systems, Lecture 19](https://www.youtube.com/watch?v=6It02qpjHQ8) · [Mike, the Mathematician: Discrete Dynamical Systems](https://www.youtube.com/watch?v=9T3NeytFmy4)

### Mastery checklist: diskrete modeller

---

## 5. Optimeringsmodeller

### 5.1 Optimering med ét og flere variable (ca. 2 t)
- **Målfunktion og bibetingelse:** opstil hvad der maksimeres og hvilke grænser der gælder.
- **Kritiske punkter:** $f'=0$ og tjek af min/max.
- **Typisk opgave:** maksimér areal eller profit under en betingelse.

**Ressourcer:** [Paul's Online Notes: Optimization](https://tutorial.math.lamar.edu/Classes/CalcI/Optimization.aspx) · [Jason Bramburger: Optimization and Sensitivity Analysis, Lecture 3](https://www.youtube.com/watch?v=BR_vjTEP14M)

### 5.2 Lagrange-multiplikatorer (ca. 1,5 t)
- **Idé:** $\nabla f=\lambda\nabla g$ ved optimum på bibetingelsen $g=c$.
- **Skyggepris:** $\lambda$ fortæller hvor meget optimum ændrer sig når grænsen ændres.

**Ressourcer:** [Dr. Trefor Bazett: Lagrange Multipliers, Geometric Meaning & Full Example](https://www.youtube.com/watch?v=8mjcnxGMwFo) · [Jason Bramburger: Lagrange Multipliers, Lecture 6](https://www.youtube.com/watch?v=bRTZARYISII) · [Jason Bramburger: Constrained Modelling and Shadow Pricing, Lecture 7](https://www.youtube.com/watch?v=SY6NvKj0fRM) · [Paul's Online Notes: Lagrange Multipliers](https://tutorial.math.lamar.edu/Classes/CalcIII/LagrangeMultipliers.aspx)

### 5.3 Lineær programmering (ca. 1,5 t)
- **Model, grafisk løsning og simplex-ideen** som i Applied mathematics emne 5.

**Ressourcer:** [The Organic Chemistry Tutor: Linear Programming](https://www.youtube.com/watch?v=Bzzqx1F23a8) · [StatQuest: Linear Programming and the Simplex Algorithm](https://www.youtube.com/watch?v=h5o1n1QMcmM)

### Mastery checklist: optimering

---

## 6. Datafit og validering

### 6.1 Mindste kvadraters metode (ca. 2 t)
- **Idé:** vælg parametre der minimerer summen af kvadrerede residualer.
- **Lineær og ikke-lineær tilpasning;** transformér data hvis modellen er eksponentiel.

**Ressourcer:** [StatQuest: The Main Ideas of Fitting a Line to Data](https://www.youtube.com/watch?v=PaFPbb66DxQ) · [Khan Academy: Introduction to residuals and least squares regression](https://www.youtube.com/watch?v=yMgFHbjbAW8) · [Jason Bramburger: Fitting Data to Linear Models, Lecture 21](https://www.youtube.com/watch?v=JlDCfTGkJZc) · [Jason Bramburger: Fitting Nonlinear Models with LASSO Regression, Lecture 22](https://www.youtube.com/watch?v=IglP4Zjhefw)

### 6.2 Validering og overfitting (ca. 2 t)
- **Validering:** sammenlign modellen med data den ikke blev tilpasset på.
- **Residualplot:** mønstre i residualer afslører en forkert model.
- **Overfitting:** for mange parametre rammer støjen, ikke fænomenet.

**Ressourcer:** [IBM Technology: Overfitting, Underfitting, and Bad Data](https://www.youtube.com/watch?v=0RT2Q0qwXSA)

### Mastery checklist: datafit og validering

---

## 7. Sensitivitetsanalyse

### 7.1 Parameterfølsomhed (ca. 2 t)
- **Idé:** ryst en parameter lidt og se hvor meget outputtet flytter sig.
- **Relativ følsomhed:** $\frac{\Delta y/y}{\Delta p/p}$.
- **Typisk opgave:** rangér parametre efter betydning og vurdér hvilke der skal måles nøjagtigt.

**Ressourcer:** [Razavi Science Lab: Introduction to Sensitivity Analysis](https://www.youtube.com/watch?v=H-XU9BDWjUA) · [Jason Bramburger: Optimization and Sensitivity Analysis, Lecture 3](https://www.youtube.com/watch?v=BR_vjTEP14M)

### Mastery checklist: sensitivitet

---

## Links

- [[Mathematical Modelling|Kursusforside]]
- [[Courses/Mathematical Modelling/Begreber|Begreber]]
- [[Reference/Formelsamling/Oversigt|Formelsamling]]
- [[Self-Tests/Mathematical Modelling Test|Selvtest]]
- [[Study-Roadmap]]
