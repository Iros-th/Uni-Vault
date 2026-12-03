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

Emnerne bygger på [[Applied mathematics introduction lection 1|kursusstart-noten]], [[Lection 1 Introduction to applied mathematics|Lection 1]], [[Lection 2 continuation of proofs|Lection 2]], [[Lection 3 Operations research|Lection 3]], [[Proofs Part I]], [[Proofs Part II]], [[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 1|Problem Set 1]], [[Courses/Introduction to applied mathematics/Proofs (Brander)/Problem Set 2|Problem Set 2]] og [[Courses/Introduction to applied mathematics/Cheat Sheet|Cheat Sheet]]. Emne 4 til 9 følger kursets projekter i efteråret og januar (kursus 02525, 10 ECTS; projektindholdet varierer fra år til år ifølge kursusbasen).

★ = video fra kanalen [Computer Engineering Jitty](https://www.youtube.com/@compengineerjitty).

## Oversigt

| # | Emne |
| --- | ------ |
| 1 | Bevisteknik (direkte, kontraposition, modstrid, modeksempel) |
| 2 | Mængder, funktioner og tælleargumenter |
| 3 | Induktion og stærk induktion |
| 4 | Komplekse tal og grupper (bevisprojekt, del B) |
| 5 | Operations Research: lineær og heltalsprogrammering |
| 6 | Filtrering og billedanalyse |
| 7 | Aktiv fartpilot (andenordens differentialligninger) |
| 8 | Geometri |
| 9 | Filmanbefaling (collaborative filtering) |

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

## 4. Komplekse tal og grupper (bevisprojekt, del B)

### 4.1 De komplekse tal som $\mathbb{R}\times\mathbb{R}$ (ca. 1,5 t)
- **Definition:** $\mathbb{C}:=\mathbb{R}\times\mathbb{R}$, skrevet $a+ib$, med $(a+ib)+(c+id)=(a+c)+i(b+d)$ og $(a+ib)(c+id)=(ac-bd)+i(ad+bc)$.
- **Egenskaber:** multiplikation er associativ og kommutativ; $1=1+i\cdot0$ er det entydige multiplikative identitetselement.
- **Invers:** for $z=x+iy\neq0$ er $z^{-1}=\frac{x}{x^2+y^2}-i\,\frac{y}{x^2+y^2}$, og den er entydig.
- **Se også:** [[Courses/Introduction to applied mathematics/Uger/Uge 13 - Mathematical proofs (del B)|Uge 13]] og [[Proofs Part II]].

### 4.2 Grupper (ca. 1 t)
- **Gruppe:** en mængde $G$ med en binær operation $\ast$ der er associativ, har et neutralt element $e$ ($e\ast x=x\ast e=x$), og hvor hvert $x$ har en invers $x^{-1}$ ($x\ast x^{-1}=x^{-1}\ast x=e$).
- **Eksempler:** $(\mathbb{C}\setminus\{0\},\cdot)$; bijektive afbildninger $\mathbb{R}\to\mathbb{R}$ med sammensætning. Injektive afbildninger med sammensætning er ikke en gruppe (ikke-surjektive afbildninger har ingen invers).

### Mastery checklist: komplekse tal og grupper

---

## 5. Operations Research: lineær og heltalsprogrammering

### 5.1 Lineær programmering (ca. 2 t)
- **Model:** maksimer eller minimer $\sum_j c_jx_j$ under $\sum_j A_{ij}x_j\le b_i$ for alle $i$ og $x_j\ge0$.
- **Opstilling:** beslutningsvariable, målfunktion og begrænsninger ud fra en tekstopgave.
- **Grafisk metode** (to variable): optimum ligger i et hjørne af det tilladte område; **simplex** går fra hjørne til hjørne.
- **Løsning i Python** med PuLP.

**Ressourcer:** [The Organic Chemistry Tutor: Linear Programming](https://www.youtube.com/watch?v=Bzzqx1F23a8) · [StatQuest: Optimization with Linear Programming (and the Simplex Algorithm)](https://www.youtube.com/watch?v=h5o1n1QMcmM)

### 5.2 Heltalsprogrammering og binære variable (ca. 2 t)
- **Heltalskrav:** $x_j\in\mathbb{N}_0$; binære variable $y\in\{0,1\}$ for ja/nej-beslutninger.
- **Logiske betingelser:** "højst én af to" $x_1+x_2\le1$, "kun hvis" $x_1\le x_2$, "begge eller ingen" $x_1=x_2$.
- **Fast omkostning:** $x\le My$ kobler en mængde $x$ til om en aktivitet $y$ er valgt.
- **Klassiske modeller:** rygsækproblemet (knapsack) og tildelingsproblemet (assignment).

### 5.3 Løsningsmetoder: branch and bound og heuristikker (ca. 1,5 t)
- **LP-relaksation:** fjern heltalskravene; for et maksimeringsproblem er $\mathrm{Opt(LP)}\ge\mathrm{Opt(MIP)}$, så relaksationen giver en øvre grænse.
- **Branch and bound:** del op på en ikke-heltallig variabel og skær grene væk, hvis grænsen er dårligere end bedste kendte heltalsløsning.
- **Handelsrejsendes problem (TSP):** korteste rundtur gennem alle byer; grådig konstruktion og lokalsøgning (byt to kanter) giver gode, men ikke garanteret optimale løsninger.

### Mastery checklist: Operations Research

---

## 6. Filtrering og billedanalyse

### 6.1 Signaler, foldning og mean-filter (ca. 1,5 t)
- **Signal:** målinger $y_i=f(x_i)+\varepsilon_i$; et billede er en matrix af pixelværdier.
- **Foldning:** vend kernen $h$, gang elementvis med signalet og summer; kernen $(\tfrac13,\tfrac13,\tfrac13)$ giver lokalt gennemsnit.
- **Mean-filter** med radius $K$: $\hat p_{i,j}=\frac{1}{(2K+1)^2}\sum_{k=i-K}^{i+K}\sum_{l=j-K}^{j+K}p_{k,l}$.

**Ressourcer:** [3Blue1Brown: But what is a convolution?](https://www.youtube.com/watch?v=KuXjwB4LzSA)

### 6.2 Kantdetektion (ca. 1 t)
- **Diskret afledt:** $f(x+1)-f(x)$, dvs. foldning med kernen $[-1,1]$.
- **Gradient:** $\nabla f=(D_x,D_y)$ og størrelsen $\|\nabla f\|=\sqrt{D_x^2+D_y^2}$, der er stor ved kanter.

### 6.3 Medianfilter, randbetingelser og segmentering (ca. 1,5 t)
- **Medianfilter:** erstat pixlen med medianen af vinduet; robust over for enkeltstående støjpixels og ikke en foldning (medianen er ikke lineær).
- **Randbetingelser:** zero padding, replikation af randværdier eller spejling.
- **Segmentering ved tærskel:** vælg tærskelværdier $\tau$ ud fra histogrammet over pixelværdier; filtrering før segmentering gør histogrammets toppe smallere.

### Mastery checklist: filtrering

---

## 7. Aktiv fartpilot (andenordens differentialligninger)

### 7.1 Første- og andenordens lineære differentialligninger (ca. 2 t)
- **Førsteorden:** $x'+p(t)x=q(t)$ har løsningerne $x(t)=e^{-P(t)}\left(\int e^{P(t)}q(t)\,dt+k\right)$, hvor $P'=p$.
- **Andenorden:** $x''+bx'+cx=0$ med karakteristisk polynomium $z^2+bz+c$ og rødder $\lambda_1,\lambda_2$:
  - to forskellige reelle rødder: $x=k_1e^{\lambda_1t}+k_2e^{\lambda_2t}$
  - dobbeltrod $\lambda$: $x=(k_1t+k_2)e^{\lambda t}$
  - komplekse rødder $\alpha\pm i\beta$: $x=e^{\alpha t}(k_1\cos\beta t+k_2\sin\beta t)$
- **Stabilitet:** alle løsninger går mod 0 netop når $\mathrm{Re}\,\lambda_j<0$ for begge rødder.
- **Dæmpning** ($c>0$): overdæmpet for $b>2\sqrt c$, kritisk dæmpet for $b=2\sqrt c$, underdæmpet for $0<b<2\sqrt c$.

**Ressourcer:** [Paul's Online Notes: Second Order DE](https://tutorial.math.lamar.edu/Classes/DE/IntroSecondOrder.aspx)

### 7.2 Controller og simulering (ca. 1,5 t)
- **Controller:** ønsket acceleration ud fra afstand og relativ fart, fx $a=c\,(d-d_{\text{sik}})$ plus et led i $v_{\text{rel}}$, begrænset af bilens fysiske grænser.
- **Simulering med Eulers metode:** $s\leftarrow s+\Delta t\,v$, $v\leftarrow v+\Delta t\,a$ i hvert tidsskridt.
- **Afrapportering:** poster med plots af afstand og acceleration.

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

## 9. Filmanbefaling (collaborative filtering)

### 9.1 Similaritet og nærmeste naboer (ca. 2 t)
- **Ratingmatrix** $\mathbf R$ ($N$ brugere gange $M$ film); manglende ratings gemmes som manglende værdier, ikke som 0.
- **Similaritetsmål:** $S=\frac{1}{1+D}$ med euklidisk eller Manhattan-afstand $D$, eller Pearson-korrelation $S(a,b)=\frac{\operatorname{Cov}(\mathbf R_a,\mathbf R_b)}{\sigma_{\mathbf R_a}\sigma_{\mathbf R_b}}\in[-1,1]$.
- **User-based filtering:** forudsig bruger $a$'s rating af en film ud fra de $k$ mest lignende brugere (KNN), som simpelt gennemsnit, similaritetsvægtet gennemsnit eller vægtet og korrigeret for hver brugers gennemsnit $\bar R$.
- **Se også:** [[Courses/Introduction to applied mathematics/Filmanbefaling/Teori - collaborative filtering|Teori, collaborative filtering]].

### Mastery checklist: filmanbefaling

---

## Links

- [[Courses/Introduction to applied mathematics/Introduction to applied mathematics|Kursusforside]]
- [[Courses/Introduction to applied mathematics/Cheat Sheet|Cheat Sheet]]
- [[Flashcards/Proofs Flashcards|Flashcards]]
- [[Self-Tests/Proofs Test|Selvtest]]
- [[Courses/Introduction to applied mathematics/Past Exams|Tidligere eksamenssæt]]
- [[Study-Roadmap]]
