---
publish: true
title: Speedrun Map (Applied mathematics)
course: Introduction to applied mathematics
type: speedrun-map
tags:
  - Matematik
  - applied-math
  - speedrun
  - studieplan
---

# Speedrun Map: Introduction to applied mathematics

Emnerne står i den rækkefølge, der bygger bedst oven på hinanden. Faget er bestå/ikke-bestå (eksamen og rapporter), og vægten ligger på forståelse og rene beviser. Se [[Courses/Introduction to applied mathematics/Introduction to applied mathematics|kursusforsiden]].

Emnerne bygger på [[Applied mathematics introduction lection 1|kursusstart-noten]], [[Lection 1 Introduction to applied mathematics|Lection 1]], [[Lection 2 continuation of proofs|Lection 2]], [[Lection 3 Operations research|Lection 3]], [[Proofs Part I]], [[Proofs Part II]], [[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 1|Problem Set 1]], [[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 2|Problem Set 2]] og [[Courses/Introduction to applied mathematics/Cheat Sheet|Cheat Sheet]]. Emne 4 til 8 følger de 7 projekttitler fra første forelæsning.

★ = video fra kanalen [Computer Engineering Jitty](https://www.youtube.com/@compengineerjitty).

## Oversigt

| # | Emne |
| --- | ------ |
| 1 | Bevisteknik (direkte, kontraposition, modstrid, modeksempel) |
| 2 | Mængder, funktioner og tælleargumenter |
| 3 | Induktion og stærk induktion |
| 4 | Grænseværdidefinitionen (epsilon-delta) |
| 5 | Operations Research: optimering og datafit |
| 6 | Filtrering |
| 7 | Fartpilot (styring og differentialligninger) |
| 8 | Geometri |

## 1. Bevisteknik

### 1.1 Hvad er et bevis (ca. 1 t)
- **Axiom:** udsagn vi accepterer uden bevis, fx $a+b=b+a$ for reelle tal. Se [[Glossary#axiom|Axiom]].
- **Definition, sætning, bevis:** byggeklodserne; hvert skridt skal være tvunget. Se [[Reference/Matematik/Matematiske begreber|Matematiske begreber]].
- **Beviets skelet:** antag hypotesen, brug gyldige regler, nå konklusionen. Se [[Proofs Part I]].
- **"Prove or disprove":** afgør først om udsagnet er sandt; vælg så bevis eller modeksempel.
- **Notation:** $\mathbb{N},\mathbb{Z},\mathbb{Q},\mathbb{R},\mathbb{C}$, $\forall$, $\exists$. Se [[Reference/Matematik/Logiske symboler|Logiske symboler]] og [[Reference/Matematik/Talmaengder|Talmængder]].

**Ressourcer:** [★ Jitty: Introduction to Logical Reasoning](https://www.youtube.com/watch?v=dFqngzk1N8g) · [★ Jitty: Introduction to Axioms for Proofs](https://www.youtube.com/watch?v=3Gs6P0pmaTM) · [Dr. Trefor Bazett: 9 tips to help you PROVE MATH THEOREMS](https://www.youtube.com/watch?v=-6b-tQEBUT8)

### 1.2 Direkte bevis (ca. 1 t)
- **Metode:** antag $P$, brug definitioner, nå $Q$.
- **Typisk opgave:** lige + lige er lige; produkt og sum af rationale tal er rationalt ([[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 1|Problem Set 1]] opg. 3).
- **Definition-først-vane:** skriv altid "lad $a=2m$, $b=2n$" ud fra definitionen før du regner.

**Ressourcer:** [★ Jitty: Direct Proofs for Even, Odd, Divisibility, and Modular Equivalence](https://www.youtube.com/watch?v=JMi4yDod0MQ)

### 1.3 Kontraposition (ca. 1 t)
- **Ækvivalens:** $P\Rightarrow Q$ er det samme som $\lnot Q\Rightarrow\lnot P$. Se [[Glossary#contrapositive|Kontraposition]].
- **Hvornår:** når negationerne er lettere at arbejde med; eksempel: $n^2$ lige giver $n$ lige.
- **Fælde:** forveksl ikke med det omvendte udsagn $Q\Rightarrow P$ (det er ikke ækvivalent).

**Ressourcer:** [★ Jitty: Introduction to Proofs By Contrapositive](https://www.youtube.com/watch?v=P1clQY-C2cU) · [★ Jitty: Conditionals and Biconditionals](https://www.youtube.com/watch?v=pLvSJey4PAw)

### 1.4 Modstridsbevis (ca. 1,5 t)
- **Metode:** antag det modsatte, led det til noget umuligt. Se [[Glossary#proof-by-contradiction|Modstrid]].
- **Klassiker:** $\sqrt2$ er irrationel ($p^2=2q^2$, begge lige, bryder "ingen fælles faktor").
- **Reciprokværdi af irrationelt tal** er irrationelt ([[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 1|Problem Set 1]] opg. 2b).
- **Hvornår:** "kun"/"ingen"-påstande og når et direkte angreb er svært.

**Ressourcer:** [★ Jitty: Proof by Contradiction Worked Examples](https://www.youtube.com/watch?v=_H8fxyCX2jo) · [blackpenredpen: Proving sqrt(2) is irrational](https://www.youtube.com/watch?v=BhFf0nJ5VOg) · [blackpenredpen: 2 legit proofs & 1 false proof](https://www.youtube.com/watch?v=hfuibrZTJj8) · [bprp math basics: x rational, y irrational, then x+y irrational](https://www.youtube.com/watch?v=EqT_zqoawsM)

### 1.5 Modeksempel og entydighed (ca. 1,5 t)
- **Modeksempel:** ét tilfælde dræber en "for alle"-påstand, men beviser aldrig noget. Se [[Glossary#counterexample|Modeksempel]].
- **Eksempel fra forelæsningen:** $x^2+1=0$ har ingen reel rod, så "alle andengradspolynomier har en reel rod" er falsk.
- **Bevis ved tilfælde:** del op i fx lige/ulige og vis begge.
- **Entydighed:** antag to objekter med egenskaben og vis de er ens (identitetselementet er entydigt, [[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 1|Problem Set 1]] opg. 1).

**Ressourcer:** [★ Jitty: Proof by Counterexample Worked Examples](https://www.youtube.com/watch?v=AzQWIdY3kk8) · [★ Jitty: Proof by Cases](https://www.youtube.com/watch?v=Y5LxP2uvTQ8) · entydighed: ingen specifik video fundet, brug [[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 1|Problem Set 1]] opg. 1.

### Mastery checklist: bevisteknik

---

## 2. Mængder, funktioner og tælleargumenter

### 2.1 Injektiv, surjektiv, bijektiv (ca. 1,5 t)
- **Injektiv:** forskellige input giver forskellige output. Se [[Glossary#injective|Injektiv]].
- **Surjektiv:** hvert output rammes. Se [[Glossary#surjective|Surjektiv]].
- **Bijektiv:** begge dele; giver invers funktion og $|A|=|B|$. Se [[Glossary#bijection|Bijektion]].
- **Typisk opgave:** vis eller afvis injektiv/surjektiv for en given $f$ (tjek altid domæne og codomæne).
- **Bijektion mellem intervaller:** $\tan:(-\pi/2,\pi/2)\to\mathbb{R}$ ([[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 2|Problem Set 2]] opg. 4).

**Ressourcer:** [★ Jitty: Injective, Surjective, and Bijective Functions](https://www.youtube.com/watch?v=Rx5RXPz0o3c) · [TrevTutor: Injective, Surjective and Bijective](https://www.youtube.com/watch?v=bZred_Ksz2k)

### 2.2 Tælle på to måder (ca. 1 t)
- **Idé:** tæl samme mængde to veje; de to tal er ens, så får du en identitet gratis.
- **Eksempel:** $1+\dots+n=n(n+1)/2$ ved parring af $k$ med $n+1-k$.
- **Antal delmængder:** en mængde med $k$ elementer har $2^k$ delmængder (fordobles for hvert nyt element).

### 2.3 Kardinalitet af uendelige mængder (ca. 1,5 t)
- **Samme størrelse = bijektion:** $f(n)=2n$ viser $|\mathbb{Z}|=|2\mathbb{Z}|$ selvom $2\mathbb{Z}\subset\mathbb{Z}$.
- **Tællelig vs. overtællelig:** $\mathbb{N},\mathbb{Z},\mathbb{Q}$ er tællelige; $\mathbb{R}$ er ikke (Cantors diagonalargument).
- **Typisk opgave:** konstruer en eksplicit bijektion og vis begge retninger.

**Ressourcer:** [Dr. Trefor Bazett: Integers & Rationals are both infinite but is it the SAME infinity?](https://www.youtube.com/watch?v=WQWkG9cQ8NQ) · [Dr. Trefor Bazett: Cantor's Diagonal Argument](https://www.youtube.com/watch?v=0HF39OWyl54) · [TrevTutor: Countable and Uncountable Sets](https://www.youtube.com/watch?v=Z_Rr4d-3fFY)

### 2.4 Talmængder og rationale tal (ca. 1 t)
- **Rationalt tal:** $p/q$ med heltal og $q\neq0$. Se [[Glossary#rational|Rationalt]] og [[Glossary#irrational|Irrationalt]].
- **Lukkethed:** sum og produkt af rationale er rationale ([[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 1|Problem Set 1]]).
- **Symboler:** [[Reference/Matematik/Matematiske symboler|Matematiske symboler]].

### Mastery checklist: mængder og funktioner

---

## 3. Induktion og stærk induktion

### 3.1 Simpel induktion på formler (ca. 2 t)
- **Struktur:** basistilfælde, induktionsantagelse $P(k)$, induktionsskridt $P(k+1)$. Se [[Glossary#induction|Induktion]], [[Glossary#base-case|Basistilfælde]] og [[Glossary#inductive-step|Induktionsskridt]].
- **Summer:** $1+\dots+n=n(n+1)/2$ og $\sum 1/(i(i+1))=n/(n+1)$ ([[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 2|Problem Set 2]] opg. 3).
- **Skridtet:** læg næste led til begge sider og omform til formlen med $k+1$.
- **Typisk opgave:** bevis en sum- eller ulighedsformel for alle $n\ge n_0$.

**Ressourcer:** [blackpenredpen: Prove by induction, sum of the first n cubes](https://www.youtube.com/watch?v=w362XRZy5as) · [Dr. Trefor Bazett: Intro to Mathematical Induction](https://www.youtube.com/watch?v=GdM_iA1Zek4) · [Khan Academy: Proof by induction](https://www.youtube.com/watch?v=wblW_M_HVQ8) · [MIT OCW: Contradiction and Induction (6.042J)](https://www.youtube.com/watch?v=_NYsYuzMLs0) · ★ Jitty har ikke en induktionsvideo; hans [★ Telescoping Series Test](https://www.youtube.com/watch?v=ZdTHqG2m-aE) hjælper kun med at genkende teleskopsummen i $1/(i(i+1))$.

### 3.2 Induktion på kombinatorik og uligheder (ca. 1 t)
- **Delmængder:** $S_k$ har $2^k$ delmængder ([[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 2|Problem Set 2]] opg. 2).
- **Ulighed:** $n!<n^n$ og lignende kræver at du ser hvilken side der vokser hurtigst.
- **Binomialkoefficienter** som identitet ved induktion.

**Ressourcer:** [MathDoctorBob: n! less than n^n](https://www.youtube.com/watch?v=NsO6nh42oPo) · [Mu Prime Math: Binomial Coefficients Identity with Induction](https://www.youtube.com/watch?v=-qxZYAiMRBU) · [The Organic Chemistry Tutor: Induction Divisibility](https://www.youtube.com/watch?v=8J7Bft3BN0g)

### 3.3 Stærk induktion (ca. 1,5 t)
- **Forskel:** i skridtet må du antage $P$ for alle værdier op til $k$, ikke kun $k$.
- **Basistilfælde-reglen:** lige så mange basistilfælde som skridtet rækker tilbage (to tilbage giver to basistilfælde).
- **Klassiker:** alle heltal $n\ge2$ har en primfaktorisering ([[Proofs Part II]]).
- **Se også:** [[Glossary#strong-induction|Stærk induktion]].

**Ressourcer:** [blackpenredpen: A Strong Induction Proof](https://www.youtube.com/watch?v=Cey_kU2UaXE) · [Dr. Trefor Bazett: Strong Induction, Intro and Full Example](https://www.youtube.com/watch?v=rfA0h9udl7E) · [MIT OCW: 1.8.4 Strong Induction](https://www.youtube.com/watch?v=TUueMeRooBk)

### 3.4 Fibonacci og rekursion (ca. 1,5 t)
- **Rekursionen:** $F(1)=F(2)=1$, $F(n)=F(n-1)+F(n-2)$. Se [[Glossary#fibonacci|Fibonacci]] og [[Glossary#recurrence|Rekursion]].
- **Opgaven:** $F(n)>n^2$ for $n\ge14$ med to basistilfælde $F(14)=377$, $F(15)=610$ ([[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 2|Problem Set 2]] P5b).
- **Afvisning:** der findes ingen $n_0$ med $F(n)<n^2$ for alle $n\ge n_0$ (P5a, følger af P5b).
- **Algebra-tricket:** $k^2+(k-1)^2-(k+1)^2=k^2-4k>0$.

**Ressourcer:** [Eddie Woo: Induction, Fibonacci Sequence](https://www.youtube.com/watch?v=fG-_Efm9ckM) · [Dr. Yorgey: Proof by strong induction, Fibonacci numbers](https://www.youtube.com/watch?v=MazS9Sm4Oak)

### Mastery checklist: induktion

---

## 4. Grænseværdidefinitionen, epsilon-delta

### 4.1 Hvad en grænseværdi er (ca. 1 t)
- **Intuition:** $f(x)$ kommer vilkårligt tæt på $L$ når $x$ kommer tæt på $a$. Se [[Glossary#limit|Limit]].
- **Ensidige grænser** og at $\lim$ findes kun hvis begge sider er ens.
- **Kontinuitet** som $\lim_{x\to a}f(x)=f(a)$. Se [[Glossary#continuity|Kontinuitet]].

**Ressourcer:** [★ Jitty: What is a Limit, Calc I Introduction](https://www.youtube.com/watch?v=Om_F2BArlA8) · [★ Jitty: A Complete Guide for One-Sided Limits](https://www.youtube.com/watch?v=blp35VtppIU) · [★ Jitty: What is the Definition of Continuity](https://www.youtube.com/watch?v=oX0ZkjDUDFA)

### 4.2 Epsilon-delta-beviser (ca. 3 t)
- **Definitionen:** for ethvert $\varepsilon>0$ findes $\delta>0$ så $0<|x-a|<\delta\Rightarrow|f(x)-L|<\varepsilon$.
- **Scratch-metoden:** arbejd baglæns fra $|f(x)-L|<\varepsilon$ for at finde $\delta$ udtrykt ved $\varepsilon$.
- **Typiske opgaver:** lineær ($3x+5$), $x^2$ ved at begrænse $\delta\le1$, og et produkt af grænser.
- **Skriv-opsætning:** "lad $\varepsilon>0$, vælg $\delta=\dots$, så gælder ..." og afslut med at tjekke ulighedskæden.

**Ressourcer:** [blackpenredpen: epsilon-delta definition ultimate introduction](https://www.youtube.com/watch?v=DdtEQk_DHQs) · [Dr Peyam: Epsilon delta limit, Example 1](https://www.youtube.com/watch?v=MaPkBZMkR1U) · [Paul's Online Notes: The Definition of the Limit](https://tutorial.math.lamar.edu/Classes/CalcI/DefnOfLimit.aspx)

### Mastery checklist: epsilon-delta

---

## 5. Operations Research: optimering og datafit

### 5.1 Lineær programmering (ca. 2 t)
- **Model:** maksimer/minimer lineær målfunktion under lineære uligheder.
- **Grafisk metode:** tegn det tilladte område; optimum ligger i et hjørne.
- **Simplex-ideen:** gå hjørne for hjørne til målfunktionen ikke kan forbedres; slackvariable.
- **Typisk opgave:** opstil modellen ud fra en tekstopgave og løs grafisk.

**Ressourcer:** [The Organic Chemistry Tutor: Linear Programming](https://www.youtube.com/watch?v=Bzzqx1F23a8) · [StatQuest: Optimization with Linear Programming (and the Simplex Algorithm)](https://www.youtube.com/watch?v=h5o1n1QMcmM) · [MIT OCW: Linear Programming, LP, reductions, Simplex](https://www.youtube.com/watch?v=WwMz2fJwUCg)

### 5.2 Data-fitting og mindste kvadrater (ca. 1,5 t)
- **Idé:** vælg parametre der minimerer summen af kvadrerede residualer.
- **Residualer og fejl:** forskellen mellem data og model.
- **Typisk opgave:** tilpas en ret linje eller en simpel model til målinger.

**Ressourcer:** [StatQuest: The Main Ideas of Fitting a Line to Data (Least Squares)](https://www.youtube.com/watch?v=PaFPbb66DxQ) · [Khan Academy: Introduction to residuals and least squares regression](https://www.youtube.com/watch?v=yMgFHbjbAW8) · [Jason Bramburger: Fitting Data to Linear Models](https://www.youtube.com/watch?v=JlDCfTGkJZc)

### 5.3 Monte Carlo-simulation (ca. 1 t)
- **Idé:** estimer ved at trække mange tilfældige stikprøver.
- **Klassiker:** estimer $\pi$ med tilfældige punkter i en firkant.
- **Fejl falder** som $1/\sqrt N$; flere kørsler giver mere præcist, men langsomt.

**Ressourcer:** [MIT OCW: Monte Carlo Simulation](https://www.youtube.com/watch?v=OgO1gpXSUzU) · [MarbleScience: Monte Carlo Simulation](https://www.youtube.com/watch?v=7ESK5SaP-bc)

### 5.4 Overfitting (ca. 0,5 t)
- **Problem:** en model der rammer træningsdata perfekt men fejler på nye data.
- **Modgift:** hold testdata ude, hold modellen simpel, valider.

**Ressourcer:** [IBM Technology: Overfitting, Underfitting, and Bad Data](https://www.youtube.com/watch?v=0RT2Q0qwXSA)

### Mastery checklist: Operations Research

---

## 6. Filtrering

### 6.1 Glidende gennemsnit (ca. 1 t)
- **Idé:** erstat hver værdi med gennemsnittet af et vindue; dæmper støj.
- **Afvejning:** større vindue giver glattere kurve men mere forsinkelse.
- **Kant-problemet** ved starten og slutningen af data.

**Ressourcer:** [Numeryst: Moving Average Filter Explained](https://www.youtube.com/watch?v=Mzg3ya3LZnc) · [MATLAB: Signal Smoothing](https://www.youtube.com/watch?v=W6lCo2gSDdA)

### 6.2 Foldning (konvolution) (ca. 1 t)
- **Idé:** glidende gennemsnit er en foldning med en kerne.
- **Vægtet filter:** kernen bestemmer hvad der dæmpes.

**Ressourcer:** [3Blue1Brown: But what is a convolution?](https://www.youtube.com/watch?v=KuXjwB4LzSA)

### 6.3 Kalman-filter, intuition (ca. 1 t)
- **Idé:** vægt model og måling efter hvor meget du stoler på dem.
- **Brug:** fusionér støjfyldte målinger med en forudsigelse.

**Ressourcer:** [Visually Explained: Kalman Filters](https://www.youtube.com/watch?v=IFeCIbljreY) · [Steve Brunton: The Kalman Filter](https://www.youtube.com/watch?v=s_9InuQAx-g)

### Mastery checklist: filtrering

---

## 7. Fartpilot

### 7.1 Modelleringen som differentialligning (ca. 1,5 t)
- **Fartens ændring:** $m\,v'=F_{\text{motor}}-F_{\text{modstand}}$.
- **Løsning:** separable og lineære 1. ordens ligninger; startbetingelser.
- **Numerisk:** Eulers metode når der ikke er formel.

**Ressourcer:** [★ Jitty: What Even is the Solution to a Differential Equation?](https://www.youtube.com/watch?v=HS77_niA_Q4) · [★ Jitty: Introduction to Separable Differential Equations](https://www.youtube.com/watch?v=O_fexkwNOU8) · [★ Jitty: Integrating Factor Technique](https://www.youtube.com/watch?v=33u1lnIcabM) · [blackpenredpen: Euler's Method](https://www.youtube.com/watch?v=Pm_JWX6DI1I)

### 7.2 Regulering (PID) (ca. 1,5 t)
- **Idé:** fejl = ønsket fart minus målt fart; gas justeres efter fejlen.
- **P, I, D:** proportionalt, integrerende og differentierende led.

**Ressourcer:** [Brian Douglas: PID Control, a brief introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0) · [MATLAB: What Is PID Control?](https://www.youtube.com/watch?v=wkfEZmsQqiA)

### Mastery checklist: fartpilot

---

## 8. Geometri

### 8.1 Vektorer og skalarprodukt (ca. 3 t)
- **Vektor:** længde, retning og sum.
- **Skalarprodukt:** $\mathbf{a}\cdot\mathbf{b}=|a||b|\cos\theta$; ortogonalitet når det er 0.
- **Krydsprodukt** i 3D og areal af parallelogram.

**Ressourcer:** [3Blue1Brown: Vectors](https://www.youtube.com/watch?v=fNk_zzaMoSs) · [3Blue1Brown: Dot products and duality](https://www.youtube.com/watch?v=LyGKycYT2v0) · [3Blue1Brown: Cross products](https://www.youtube.com/watch?v=eu6i7WJeinw)

### Mastery checklist: geometri

---

## Links

- [[Courses/Introduction to applied mathematics/Introduction to applied mathematics|Kursusforside]]
- [[Courses/Introduction to applied mathematics/Cheat Sheet|Cheat Sheet]]
- [[Flashcards/Proofs Flashcards|Flashcards]]
- [[Self-Tests/Proofs Test|Selvtest]]
- [[Courses/Introduction to applied mathematics/Past Exams|Tidligere eksamenssæt]]
- [[Study-Roadmap]]
