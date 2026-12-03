---
publish: true
title: Speedrun Map (Diskret matematik)
course: Diskret matematik
type: speedrun-map
tags:
  - Matematik
  - diskret-matematik
  - speedrun
  - studieplan
---

# Speedrun Map: Diskret matematik

Kursus 01017 Diskret matematik, 5 ECTS. Kursusindholdet i kursusbasen: logik, mængder, funktioner, relationer, induktion og rekursion, modulær aritmetik, talteori, binomialkoefficienter og identiteter, inklusion-eksklusion samt endelige og uendelige grafer. Ugeplanen følger Rosen (2025-udgaven eller 8. udgave) og kapitel 6 i Beelen et al.

Emnerne står i den rækkefølge, der bygger bedst oven på hinanden. Se [[Courses/Diskret matematik/Diskret matematik|kursusforsiden]].

Emne 1 til 5 bygger på [[Courses/Diskret matematik/Aflevering 1|Aflevering 1]] (opgave A til F dækker logik, prædikatlogik, mængder, funktioner, inverse billeder og endelige mængder), [[Courses/Diskret matematik/Begreber|Begreber]] og [[Formelsamling/Diskret matematik|Formelsamlingen]] (logiske ligheder, mængdelære, kombinatorik, summer). Se også [[Flashcards/Discrete Math Flashcards|flashcards]] og [[Self-Tests/Diskret matematik Test|selvtesten]].

★ = video fra kanalen [Computer Engineering Jitty](https://www.youtube.com/@compengineerjitty).

## Oversigt

| # | Emne |
| --- | ------ |
| 1 | Udsagnslogik |
| 2 | Prædikatlogik og kvantorer |
| 3 | Mængdelære |
| 4 | Funktioner |
| 5 | Bevismetoder og induktion |
| 6 | Kombinatorik og tælling |
| 7 | Relationer |
| 8 | Rekursion og talteori |
| 9 | Grafteori og Cantor-Schröder-Bernstein |
| 10 | Polynomier og den udvidede euklidiske algoritme |

## 1. Udsagnslogik

### 1.1 Udsagn og forbindere (ca. 1,5 t)
- **Udsagn:** påstand der er enten sand eller falsk. Se [[Courses/Diskret matematik/Begreber|Begreber]].
- **Forbindere:** $\lnot,\land,\lor,\oplus,\Rightarrow,\Leftrightarrow$ og deres sandhedstabeller. Se [[Reference/Matematik/Logiske symboler|Logiske symboler]].
- **Typisk opgave:** lav sandhedstabel for en sammensat formel.

**Ressourcer:** [★ Jitty: Introduction to Logical Operations: AND, OR, NOT, XOR](https://www.youtube.com/watch?v=H8DXpsxcPOY) · [★ Jitty: Introduction to Logical Reasoning](https://www.youtube.com/watch?v=dFqngzk1N8g) · [TrevTutor: Introduction to Propositional Logic](https://www.youtube.com/watch?v=itrXYg41-V0)

### 1.2 Implikation og ækvivalens (ca. 1,5 t)
- **Implikation:** $P\Rightarrow Q$ er kun falsk når $P$ er sand og $Q$ falsk; $\equiv\lnot P\lor Q$.
- **Bikonditional:** $P\Leftrightarrow Q$ er sand når begge har samme sandhedsværdi.
- **Kontraposition:** $P\Rightarrow Q\equiv\lnot Q\Rightarrow\lnot P$; den omvendte er ikke ækvivalent.

**Ressourcer:** [★ Jitty: Conditionals and Biconditionals](https://www.youtube.com/watch?v=pLvSJey4PAw)

### 1.3 Tautologi, modstrid og logiske ligheder (ca. 1,5 t)
- **Tautologi / modstrid / kontingent:** altid sand, altid falsk, afhænger af værdierne.
- **De Morgan:** $\lnot(P\land Q)\equiv\lnot P\lor\lnot Q$ og duelt. Se [[Formelsamling/Diskret matematik|Formelsamling]].
- **Love:** distributiv, kontraposition, implikation som $\lnot P\lor Q$; brug dem til at forenkle uden tabel.

**Ressourcer:** [★ Jitty: Tautologies and Contradictions](https://www.youtube.com/watch?v=LUkIsG61yx8) · [★ Jitty: De Morgan's Law/Theorem](https://www.youtube.com/watch?v=zdDmw1DqX5I) · [★ Jitty: What Formula Sheets Miss, The Laws of Propositional Logic](https://www.youtube.com/watch?v=ILk-VTZH3y4) · [★ Jitty: Example Proofs with Laws of Propositional Logic](https://www.youtube.com/watch?v=2mOED89DwO8)

### 1.4 Sandhedssiger-og-løgner-opgaver og slutningsregler (ca. 1,5 t)
- **Metode (Aflevering 1 A):** kode "X er sandfærdig" som en variabel og tjek udsagnet mod sandhedstabellen; tilfælde der giver selvmodsigelse udelukkes.
- **Slutningsregler:** modus ponens, modus tollens, hypotetisk syllogisme, disjunktiv syllogisme.
- **Typisk opgave:** afgør hvem der lyver ud fra hvad de siger ([[Courses/Diskret matematik/Aflevering 1|Aflevering 1 A]], 3 delopgaver).

**Ressourcer:** [★ Jitty: Introduction to the Rules of Inference with Propositions](https://www.youtube.com/watch?v=_Qa5ijtxah8) · [★ Jitty: Proofs with the Rules of Inference for Propositions, Practice Problems](https://www.youtube.com/watch?v=cO9owZ5yizw) · løgner-puslespil: ingen specifik video fundet, brug [[Courses/Diskret matematik/Aflevering 1|Aflevering 1 A]] som skabelon.

### Mastery checklist: udsagnslogik

---

## 2. Prædikatlogik og kvantorer

### 2.1 Prædikater og kvantorer (ca. 1,5 t)
- **Prædikat:** udsagn med en variabel, $P(x)$.
- **Kvantorer:** $\forall$ (for alle) og $\exists$ (der findes). Se [[Reference/Matematik/Logiske symboler|Logiske symboler]].
- **Domæne:** sandhedsværdien afhænger af hvilket univers $x$ lever i.
- **Typisk opgave:** oversæt en dansk/engelsk påstand til logik og omvendt (Aflevering 1 B).

**Ressourcer:** [★ Jitty: Introduction to Predicates](https://www.youtube.com/watch?v=Wo6yjuBEOb4) · [★ Jitty: Quantified Statements with Compound Predicates](https://www.youtube.com/watch?v=bNF4WXlrygk) · [Chris Marriott: Predicate Logic](https://www.youtube.com/watch?v=fXt3tj8vXcw)

### 2.2 Indlejrede kvantorer (ca. 1,5 t)
- **Rækkefølge betyder noget:** $\forall x\exists y$ er ikke det samme som $\exists y\forall x$.
- **Fortolkning:** læs fra venstre mod højre som et spil mod en modstander.
- **Typisk opgave:** afgør sand/falsk for tal-påstande (fx "der findes et mindste positivt reelt tal", Aflevering 1 B, påstand 2).

**Ressourcer:** [★ Jitty: How to Interpret Nested Quantifiers](https://www.youtube.com/watch?v=J7SAZcgXgho)

### 2.3 Negation af kvantorer (ca. 1 t)
- **De Morgan for kvantorer:** $\lnot\forall x\,P(x)\equiv\exists x\,\lnot P(x)$ og $\lnot\exists x\,P(x)\equiv\forall x\,\lnot P(x)$.
- **Mekanisk regel:** byt kvantor og negér prædikatet.

**Ressourcer:** [★ Jitty: De Morgan's Theorem for Quantified and Nested Quantified Statements](https://www.youtube.com/watch?v=mYeNyzXgi7o)

### 2.4 Slutningsregler for kvantorer (ca. 1 t)
- **Universal instantiering og generalisering, eksistens-instantiering og -generalisering.**
- **Typisk opgave:** bevis en konklusion ud fra kvantificerede præmisser.

**Ressourcer:** [★ Jitty: Introduction to the Rules of Inference for Quantified Statements](https://www.youtube.com/watch?v=P3Hub3wuRSE) · [★ Jitty: Proofs with the Rules of Inference for Quantified Statements, Practice Problems](https://www.youtube.com/watch?v=-UJU98TR5RM)

### Mastery checklist: prædikatlogik

---

## 3. Mængdelære

### 3.1 Mængder, delmængder og potensmængde (ca. 1,5 t)
- **Notation:** $\in,\subseteq,\emptyset,|A|$; element er ikke delmængde.
- **Potensmængde:** $|\mathcal P(A)|=2^{|A|}$.
- **Kartesisk produkt:** $|A\times B|=|A|\cdot|B|$.

**Ressourcer:** [★ Jitty: Introduction to Set Theory: Cardinality, Within, Null Set, and Subsets](https://www.youtube.com/watch?v=IZS4ehWKPhs) · [★ Jitty: Nested Sets with Subsets and Elements, Practice Problems](https://www.youtube.com/watch?v=_zjiQBfj4mI) · [★ Jitty: How to Find Power Sets](https://www.youtube.com/watch?v=WgO2gerDonQ) · [★ Jitty: How to Solve Cartesian Products](https://www.youtube.com/watch?v=fqRU4VpJEW4)

### 3.2 Mængdeoperationer (ca. 1,5 t)
- **Union, fællesmængde, komplement, differens, symmetrisk differens.**
- **Venn-diagrammer** til tre mængder.
- **Inklusion-eksklusion (to mængder):** $|A\cup B|=|A|+|B|-|A\cap B|$.

**Ressourcer:** [★ Jitty: Introduction to Union and Intersection of Sets](https://www.youtube.com/watch?v=TkIn4RIsR78) · [★ Jitty: Venn Diagrams with Union, Intersection, and Complement](https://www.youtube.com/watch?v=BIwhtmR1QbI) · [★ Jitty: Difference and Symmetric Difference](https://www.youtube.com/watch?v=uIp_KAWn-B4) · [★ Jitty: Unions and Intersections of Sequences of Sets](https://www.youtube.com/watch?v=bPFwVzy7urE)

### 3.3 Mængdeidentiteter og delmængdebeviser (ca. 2 t)
- **De Morgan for mængder:** $\overline{A\cup B}=\overline A\cap\overline B$.
- **Bevis for lighed:** vis $\subseteq$ begge veje med element-argument ("lad $x\in\dots$").
- **Aflevering 1 C:** hvorfor $A\cup C=B\cup C$ alene ikke giver $A=B$, men begge betingelser sammen gør.

**Ressourcer:** [★ Jitty: Introduction to Set Identities and Some Chatter](https://www.youtube.com/watch?v=txqWl1u91kM) · [★ Jitty: Subset Proofs](https://www.youtube.com/watch?v=JQdx4dYM7CA)

### Mastery checklist: mængdelære

---

## 4. Funktioner

### 4.1 Injektiv, surjektiv, bijektiv (ca. 2 t)
- **Injektiv, surjektiv, bijektiv** og hvordan man viser hver. Se [[Glossary#injective|Injektiv]], [[Glossary#surjective|Surjektiv]], [[Glossary#bijection|Bijektion]].
- **Domæne og codomæne betyder noget:** $x\mapsto x^2$ er ikke injektiv på $\mathbb R$, men på $[0,\infty)$.
- **Typisk opgave:** klassificér fem funktioner (Aflevering 1 D, fx $2x+3$ på $\mathbb N$, $\sqrt x$, $\sin x$, $\lfloor\log_2x\rfloor$).

**Ressourcer:** [★ Jitty: Injective, Surjective, and Bijective Functions](https://www.youtube.com/watch?v=Rx5RXPz0o3c) · [TrevTutor: Injective, Surjective and Bijective](https://www.youtube.com/watch?v=bZred_Ksz2k)

### 4.2 Inverse billeder og invers funktion (ca. 1,5 t)
- **Urbillede:** $f^{-1}(S)=\{x\mid f(x)\in S\}$ findes selv uden invers funktion.
- **Invers funktion** findes kun for bijektioner.
- **Sammensætning:** $(g\circ f)(x)=g(f(x))$.
- **Typisk opgave:** find $f^{-1}(\{1\})$, $f^{-1}$ af et interval for $x^2$ (Aflevering 1 E).

**Ressourcer:** [Math Stats: Discrete Math, Inverse Image of an Element](https://www.youtube.com/watch?v=8gd_1Yxf-wE) · [SawFin Mathematics: Inverse Functions and Composition of Functions](https://www.youtube.com/watch?v=aQefXelCN5Y) · ★ Jitty: ingen video om dette fundet.

### 4.3 Endelige mængder og afrunding (ca. 1,5 t)
- **Aflevering 1 F:** for endelige mængder af samme størrelse er injektiv ⇔ surjektiv (duehulsprincippet i spil).
- **Gulv og loft:** $\lfloor x\rfloor,\lceil x\rceil$.
- **Typisk opgave:** bevis "hvis $f$ er 1-1, så er $f$ på", og omvendt.

**Ressourcer:** [TrevTutor: Floor and Ceiling Examples](https://www.youtube.com/watch?v=RxNs4SwP6lk) · [TrevTutor: Pigeonhole Principle](https://www.youtube.com/watch?v=2-mxYrCNX60)

### Mastery checklist: funktioner

---

## 5. Bevismetoder og induktion

### 5.1 Direkte bevis og talteori-aksiomer (ca. 1,5 t)
- **Direkte bevis** med definitioner (lige/ulige, delelighed). Se [[Glossary#direct-proof|Direkte bevis]].
- **Aksiomer for heltal:** lukkethed, paritet.
- **Se også:** [[Proofs Part I]] i faget Introduction to applied mathematics, samme stof.

**Ressourcer:** [★ Jitty: Introduction to Axioms for Proofs](https://www.youtube.com/watch?v=3Gs6P0pmaTM) · [★ Jitty: Direct Proofs for Even, Odd, Divisibility, and Modular Equivalence](https://www.youtube.com/watch?v=JMi4yDod0MQ)

### 5.2 Kontraposition, modstrid, modeksempel, tilfælde (ca. 2 t)
- **Kontraposition, modstrid, modeksempel, bevis ved tilfælde.** Se [[Glossary#proof-by-contradiction|Modstrid]], [[Glossary#contrapositive|Kontraposition]], [[Glossary#counterexample|Modeksempel]].
- **Typisk opgave:** vælg metode og skriv et rent bevis.

**Ressourcer:** [★ Jitty: Introduction to Proofs By Contrapositive](https://www.youtube.com/watch?v=P1clQY-C2cU) · [★ Jitty: Proof by Contradiction Worked Examples](https://www.youtube.com/watch?v=_H8fxyCX2jo) · [★ Jitty: Proof by Counterexample](https://www.youtube.com/watch?v=AzQWIdY3kk8) · [★ Jitty: Proof by Cases](https://www.youtube.com/watch?v=Y5LxP2uvTQ8) · [TrevTutor: Discrete Math Proofs in 22 Minutes](https://www.youtube.com/watch?v=HIkIqt_ytdc) · [blackpenredpen: Proving sqrt(2) is irrational](https://www.youtube.com/watch?v=BhFf0nJ5VOg)

### 5.3 Induktion (ca. 3,5 t)
- **Simpel og stærk induktion.** Se [[Glossary#induction|Induktion]], [[Glossary#strong-induction|Stærk induktion]].
- **Typiske opgaver:** sumformler, uligheder, delelighed, rekursivt definerede følger.
- **Fælde:** antal basistilfælde ved stærk induktion.

**Ressourcer:** [blackpenredpen: Prove by induction, sum of the first n cubes](https://www.youtube.com/watch?v=w362XRZy5as) · [Dr. Trefor Bazett: Intro to Mathematical Induction](https://www.youtube.com/watch?v=GdM_iA1Zek4) · [Dr. Trefor Bazett: Strong Induction](https://www.youtube.com/watch?v=rfA0h9udl7E) · [MIT OCW: Contradiction and Induction](https://www.youtube.com/watch?v=_NYsYuzMLs0) · [Mu Prime Math: Binomial Coefficients Identity with Induction](https://www.youtube.com/watch?v=-qxZYAiMRBU) · ★ Jitty har ikke fundne induktionsvideoer.

### Mastery checklist: bevis

---

## 6. Kombinatorik og tælling

### 6.1 Sum- og produktreglen, permutationer, kombinationer (ca. 2,5 t)
- **Produktreglen / sumreglen** og deres brug i tælleopgaver.
- **Permutation:** $P(n,k)=n!/(n-k)!$ (ordnet).
- **Kombination:** $\binom nk=n!/(k!(n-k)!)$ (uordnet).
- **Typisk opgave:** kodeord, hold, ord-permutationer.

**Ressourcer:** [SawFin Mathematics: Counting Rules](https://www.youtube.com/watch?v=32MnjUdIF0c) · [TrevTutor: Combinations](https://www.youtube.com/watch?v=kWPj-Q5e9Lo) · [Dr. Trefor Bazett: Combinations Formula](https://www.youtube.com/watch?v=6KYp4zjqT6s) · ★ Jitty: ingen tælle-video fundet.

### 6.2 Binomialformlen og Pascals trekant (ca. 1,5 t)
- **Formel:** $(a+b)^n=\sum_{k}\binom nk a^{n-k}b^k$.
- **Identiteter:** $\binom nk=\binom n{n-k}$, $\sum_k\binom nk=2^n$.

**Ressourcer:** [TrevTutor: Binomial Theorem and Pascal's Triangle](https://www.youtube.com/watch?v=stfqYC13bSY)

### 6.3 Duehulsprincippet og inklusion-eksklusion (ca. 2 t)
- **Duehul:** $n+1$ objekter i $n$ kasser giver en kasse med mindst to.
- **Inklusion-eksklusion** for tre mængder.

**Ressourcer:** [TrevTutor: Pigeonhole Principle](https://www.youtube.com/watch?v=2-mxYrCNX60) · [MIT OCW: The Pigeonhole Principle](https://www.youtube.com/watch?v=4Dz4vNUxnZM) · [TrevTutor: Inclusion-Exclusion Principle](https://www.youtube.com/watch?v=GS7dIWA6Hpo)

### Mastery checklist: kombinatorik

---

## 7. Relationer

### 7.1 Binære relationer og egenskaber (ca. 2 t)
- **Relation:** delmængde af $A\times B$, repræsenteret som matrix eller digraf.
- **Egenskaber:** refleksiv, symmetrisk, antisymmetrisk, transitiv.

**Ressourcer:** [★ Jitty: Introduction to Binary Relations and Matrix Representation](https://www.youtube.com/watch?v=fvmuESDw3C4) · [★ Jitty: Properties of Relations](https://www.youtube.com/watch?v=7aECMU-a9P4) · [★ Jitty: Transitivity and Anti-Transitivity](https://www.youtube.com/watch?v=IkxTzyZO5p4)

### 7.2 Ækvivalensrelationer og ordninger (ca. 1 t)
- **Ækvivalensrelation:** refleksiv, symmetrisk og transitiv; ækvivalensklasser opdeler mængden.
- **Delvis ordning:** refleksiv, antisymmetrisk, transitiv.

**Ressourcer:** [★ Jitty: Partial Order, Strict Orders, and Equivalence Relations](https://www.youtube.com/watch?v=RKeFY_SlZIQ)

### 7.3 Sammensætning af relationer (ca. 1 t)
- **Sammensætning** med mængder, matrix eller digraf.

**Ressourcer:** [★ Jitty: Composition of Binary Relations Using Sets](https://www.youtube.com/watch?v=Vx3LjUtKGNs) · [★ Jitty: Compositions of Binary Relations Using Digraphs](https://www.youtube.com/watch?v=5SRXrwReg3c)

### Mastery checklist: relationer

---

## 8. Rekursion og talteori

### 8.1 Rekursion og strukturel induktion (ca. 1,5 t)
- **Rekursiv definition:** basistilfælde plus en regel der bygger nye led ud fra tidligere (Fibonacci $f_n=f_{n-1}+f_{n-2}$).
- **Strukturel induktion:** vis egenskaben for basiselementerne og at den bevares af den rekursive regel.
- **Summer:** $\sum i=n(n+1)/2$ og $\sum i^2=n(n+1)(2n+1)/6$ (bevises ved induktion).

**Ressourcer:** [TrevTutor: Recurrence Relations](https://www.youtube.com/watch?v=eAaP4XaB8hM) · [SawFin Mathematics: Recurrence Relations](https://www.youtube.com/watch?v=QaAQ-bKCUME) · [★ Jitty: Python Part 18, Recursion (Fibonacci, factorial)](https://www.youtube.com/watch?v=XEhNGKCbnFg)

### 8.2 Delelighed og modulær aritmetik (ca. 1,5 t)
- **Delelighed:** $a\mid b$ hvis $b=ak$ for et heltal $k$; divisionsalgoritmen $a=dq+r$ med $0\le r<d$.
- **Kongruens:** $a\equiv b\pmod m$ hvis $m\mid a-b$.
- **Regneregler** for $+$ og $\cdot$ modulo $m$.

**Ressourcer:** [★ Jitty: Introduction to Modular Arithmetic](https://www.youtube.com/watch?v=cYRjNOe_5uc)

### 8.3 Primtal, største fælles divisor og Euklids algoritme (ca. 1,5 t)
- **Aritmetikkens fundamentalsætning:** ethvert heltal $n>1$ er et entydigt produkt af primtal.
- **Euklids algoritme:** $\gcd(a,b)=\gcd(b,a\bmod b)$, gentaget til resten er 0.
- **Bézouts identitet:** der findes heltal $s,t$ med $\gcd(a,b)=sa+tb$.

### 8.4 Kongruenser og den kinesiske restsætning (ca. 1,5 t)
- **Invers modulo $m$:** $\bar a$ med $a\bar a\equiv1\pmod m$ findes netop når $\gcd(a,m)=1$.
- **Lineær kongruens** $ax\equiv b\pmod m$ løses ved at gange med $\bar a$.
- **Kinesisk restsætning:** for parvis indbyrdes primiske $m_1,\dots,m_n$ har systemet $x\equiv a_i\pmod{m_i}$ en entydig løsning modulo $m=m_1\cdots m_n$, nemlig $x=\sum a_iM_iy_i$ med $M_i=m/m_i$ og $y_i\equiv M_i^{-1}\pmod{m_i}$.

### Mastery checklist: rekursion og talteori

---

## 9. Grafteori og Cantor-Schröder-Bernstein

### 9.1 Grafer og grundbegreber (ca. 2 t)
- **Graf** $G=(V,E)$: knuder og kanter; simple grafer, multigrafer og orienterede grafer.
- **Håndtrykssætningen:** $\sum_{v\in V}\deg(v)=2|E|$, så antallet af knuder med ulige grad er lige.
- **Særlige grafer:** $K_n$, $C_n$, $K_{m,n}$; en graf er bipartit netop når den ikke har en kreds af ulige længde.
- **Repræsentation:** nabolister og nabomatricer; isomorfi af grafer.

### 9.2 Sammenhæng, Euler- og Hamilton-veje (ca. 1,5 t)
- **Vej, kreds og sammenhængende graf**; sammenhængskomponenter.
- **Euler-kreds:** en sammenhængende multigraf har en Euler-kreds netop når alle knuder har lige grad, og en Euler-vej netop når præcis 0 eller 2 knuder har ulige grad.
- **Hamilton-kreds:** besøger hver knude præcis én gang; ingen simpel nødvendig og tilstrækkelig betingelse kendes.

### 9.3 Cantor-Schröder-Bernstein-sætningen (ca. 1 t)
- **Sætning:** findes injektioner $f:A\to B$ og $g:B\to A$, så findes en bijektion mellem $A$ og $B$, dvs. $|A|=|B|$.
- **Grafteoretisk bevis:** betragt den (muligvis uendelige) graf med kanterne $a\to f(a)$ og $b\to g(b)$; hver komponent er en endelig kreds, en tovejs uendelig vej eller en envejs uendelig vej, og i hver komponent kan bijektionen vælges som $f$ eller $g^{-1}$.

### Mastery checklist: grafteori

---

## 10. Polynomier og den udvidede euklidiske algoritme

### 10.1 Polynomiumsdivision og gcd (ca. 1,5 t)
- **Divisionsalgoritmen for polynomier:** for $a(x)$ og $b(x)\neq0$ findes entydige $q(x),r(x)$ med $a=bq+r$ og $\deg r<\deg b$.
- **Største fælles divisor** af polynomier er det normerede polynomium af højest grad der deler begge.
- **Rødder:** $x_0$ er rod i $p$ netop når $(x-x_0)\mid p(x)$.

### 10.2 Den udvidede euklidiske algoritme (ca. 1,5 t)
- **Algoritme:** udfør Euklids algoritme og hold samtidig styr på koefficienterne, så $\gcd(a,b)=s\,a+t\,b$; virker for heltal og for polynomier.
- **Anvendelse:** find inverse modulo $m$ (når $\gcd(a,m)=1$ giver $sa+tm=1$, at $s\equiv a^{-1}\pmod m$).

### Mastery checklist: polynomier

---

## Links

- [[Courses/Diskret matematik/Diskret matematik|Kursusforside]]
- [[Courses/Diskret matematik/Begreber|Begreber]]
- [[Formelsamling/Diskret matematik|Formelsamling]]
- [[Flashcards/Discrete Math Flashcards|Flashcards]]
- [[Self-Tests/Diskret matematik Test|Selvtest]]
- [[Study-Roadmap]]
