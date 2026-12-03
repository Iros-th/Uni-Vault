---
publish: true
title: Speedrun Map (Matematik 1A)
course: Matematik 1A
type: reference
tags:
  - matematik-1a
  - speedrun
  - studieplan
---

# Speedrun Map: Matematik 1A

Emnerne står i den rækkefølge, der bygger bedst oven på hinanden: logik og mængder, funktioner, induktion, komplekse tal, polynomier, lineære ligningssystemer, vektorrum, lineære afbildninger, determinanter, egenværdier og differentialligninger. Se [[Courses/Matematik 1A/Matematik 1A|kursusforsiden]], [[Courses/Matematik 1A/Begreber|Begreber]] og [[Self-Tests/Matematik 1A Test|selvtesten]].

Forudsætninger fra andre fag: [[Courses/Introduction to applied mathematics/Introduction to applied mathematics|Introduction to applied mathematics]] (bevis, induktion) og [[Courses/Diskret matematik/Diskret matematik|Diskret matematik]] (logik, mængder). Fortsætter i [[Courses/Differential Equations and Infinite Series/Speedrun Map|Speedrun Map: Differentialligninger og uendelige rækker]], som genbruger egenværdier og ODE'er herfra.

★ = video fra kanalen [Computer Engineering Jitty](https://www.youtube.com/@compengineerjitty) (Discrete Math: logik, mængder, funktioner, bevisteknik, summer, og Differential Equations). Til lineær algebra, komplekse tal og induktion bruges blackpenredpen (bprp), Dr. Trefor Bazett, 3Blue1Brown, Khan Academy, Paul's Online Notes, MIT OCW og Steve Brunton.

## Oversigt

| # | Hovedemne |
| --- | --- |
| 1 | Logik, mængder og funktioner |
| 2 | Induktion og rekursion |
| 3 | Komplekse tal og polynomier |
| 4 | Lineære ligningssystemer |
| 5 | Vektorrum: span, basis, dimension |
| 6 | Lineære afbildninger, matricer og basisskift |
| 7 | Determinanter |
| 8 | Egenværdier og diagonalisering |
| 9 | Differentialligninger: 2. orden og systemer |

## 1. Logik, mængder og funktioner

**Se også:** [[Courses/Matematik 1A/Udsagns logik Uge 1|Udsagnslogik Uge 1]] og [[Courses/Diskret matematik/Begreber|Diskret matematik: Begreber]].

### 1.1 Udsagnslogik

- **Def.** Udsagn, konnektiver ($\wedge,\vee,\neg,\Rightarrow,\Leftrightarrow$) og sandhedstabeller; se [[Reference/Matematik/Logiske symboler|Logiske symboler]].
- **Def.** Logisk ækvivalens: samme sandhedsværdi for alle kombinationer.
- **Sætn.** De Morgan, kontraposition, $P\Rightarrow Q\equiv\neg P\vee Q$ og $(P\Leftrightarrow Q)\wedge P\equiv P\wedge Q$.
- **Opgavetype** "Er $(P\Leftrightarrow\neg Q)\wedge P$ logisk ækvivalent med $P\wedge\neg Q$?" (svar: ja). Løs med sandhedstabel.
- **Def.** Kvantorer og negering af kvantorer.

**Ressourcer:**
- ★ [What is a Proposition?](https://www.youtube.com/watch?v=mkJ1KbGXWNQ), ★ [Logical Operations](https://www.youtube.com/watch?v=H8DXpsxcPOY), ★ [Conditionals and Biconditionals](https://www.youtube.com/watch?v=pLvSJey4PAw), ★ [De Morgan's Law](https://www.youtube.com/watch?v=zdDmw1DqX5I), ★ [Tautologies and Contradictions](https://www.youtube.com/watch?v=LUkIsG61yx8), ★ [Converse, Inverse, Contrapositive](https://www.youtube.com/watch?v=bAZBNTaVUYw), ★ [Laws of Propositional Logic](https://www.youtube.com/watch?v=ILk-VTZH3y4), ★ [Introduction to Quantifiers](https://www.youtube.com/watch?v=kueSPV70IU0).

### 1.2 Mængder

- **Def.** Mængde, element, delmængde, fællesmængde, foreningsmængde, differens ($\setminus$); se [[Reference/Matematik/Talmaengder|Talmængder]].
- **Def.** Tallegemer $\mathbb N\subset\mathbb Z\subset\mathbb Q\subset\mathbb R\subset\mathbb C$.
- **Opgavetype** "Er $-2\in S=(\mathbb R\setminus\mathbb N)\cap\mathbb Z$?" (ja, fordi $-2\notin\mathbb N$, $-2\in\mathbb Z$).
- **Opgavetype** Venn-diagram, potensmængde og kartesisk produkt.

**Ressourcer:**
- ★ [Intro to Set Theory](https://www.youtube.com/watch?v=IZS4ehWKPhs), ★ [Union and Intersection](https://www.youtube.com/watch?v=TkIn4RIsR78), ★ [Venn Diagrams](https://www.youtube.com/watch?v=BIwhtmR1QbI), ★ [Difference and Symmetric Difference](https://www.youtube.com/watch?v=uIp_KAWn-B4), ★ [Set Identities](https://www.youtube.com/watch?v=txqWl1u91kM), ★ [Cartesian Products](https://www.youtube.com/watch?v=fqRU4VpJEW4).

### 1.3 Funktioner

- **Def.** Funktion $f:A\to B$, definitionsmængde, værdimængde og billedmængde.
- **Def.** Injektiv, surjektiv, bijektiv; invers og sammensætning; se [[Reference/Formelsamling/Funktioner|Funktioner]].
- **Metode** Bijektiv $\iff$ injektiv + surjektiv; tjek mod den angivne værdimængde (fx er $\cos:[0,\pi]\to[-1,1]$ bijektiv, men $\cos:\mathbb R\to\mathbb R$ ikke).
- **Opgavetype** afgør hvilken af seks funktioner $f_1,\dots,f_6$ der er bijektiv ved at vælge definitions- og værdimængde.
- **Opgavetype** Er $f(x)=x^2-3x+2-3|x-1|$ injektiv, og hvad er værdimængden? ([[Courses/Matematik 1A/Aflevering 1|Aflevering 1]], opg. b: opdel i $x\ge1$ og $x<1$).

**Ressourcer:**
- ★ [Definition of Functions](https://www.youtube.com/watch?v=PAz9XyD9doI), ★ [Injective, Surjective, Bijective](https://www.youtube.com/watch?v=Rx5RXPz0o3c), ★ [Function Inverses](https://www.youtube.com/watch?v=AE4smlNnmCI), ★ [Composition of Functions](https://www.youtube.com/watch?v=NuAxzCALRms).

**Mastery-checklist 1**

---

## 2. Induktion og rekursion

**Se også:** [[Courses/Introduction to applied mathematics/Introduction to applied mathematics|Introduction to applied mathematics]] (Proofs Part I/II).

### 2.1 Rekursivt definerede funktioner

- **Def.** Rekursion: startværdier og en regel, fx $f(n)=2f(n-1)+f(n-2)$.
- **Metode** Regn leddene ud ét ad gangen ; pas på indekser og startværdier.
- **Opgavetype** Find $f(n)$ for lille $n$ og gæt eller bevis en lukket form.
- **Metode** Lineære rekursioner løses med karakterligning, som ODE'er (se emne 9).

**Ressourcer:**
- Ingen Jitty. The Math Sorcerer: [Second Order Linear Homogeneous Recurrence (distinct real roots)](https://www.youtube.com/watch?v=d5jTxBNK6OU). Justin Ryan: [Closed Form of the Fibonacci Sequence](https://www.youtube.com/watch?v=SilT6i1DEe8).

### 2.2 Induktionsbeviser

- **Sætn.** Induktionsprincippet: basis + induktionsskridt giver påstand for alle $n\ge n_0$; se [[Reference/Matematik/Matematiske begreber|Induktion]].
- **Metode** Stærk induktion når $P(n)$ afhænger af flere tidligere led.
- **Opgavetype** vis ved induktion at $f(n)\ge2^n$ for alle $n\ge3$ når $f(n)=2f(n-1)+n-1$ (basis i $n=3$).
- **Opgavetype** Summer og uligheder: $\sum k^3$, $n!>2^n$.

**Ressourcer:**
- Ingen Jitty. bprp: [A Strong Induction Proof](https://www.youtube.com/watch?v=Cey_kU2UaXE), [Induction: sum of first n cubes](https://www.youtube.com/watch?v=w362XRZy5as), [Proving n! > 2^n by induction](https://www.youtube.com/watch?v=j1PWMoFnN7Q). ★ [Closed forms of common summations](https://www.youtube.com/watch?v=ail5ZT06fik) som støtte.

**Mastery-checklist 2**

---

## 3. Komplekse tal og polynomier

### 3.1 Komplekse tal

- **Def.** $z=a+bi$, konjugeret $\bar z$, modulus $|z|$ og argument $\arg z$; se [[Reference/Matematik/Talmaengder|Talmængder §5]].
- **Metode** Division: $z_2/z_1=z_2\bar z_1/|z_1|^2$ (fx $z_1=-2+2i$, $z_2=4+5i$).
- **Metode** Polær form $r(\cos\theta+i\sin\theta)=re^{i\theta}$ og de Moivre: $z^n=r^ne^{in\theta}$ (fx $z_1^4$ i polær form).
- **Opgavetype** Konvertér mellem rektangulær og polær form; find $n$'te rødder af et komplekst tal.
- **Sætn.** Eulers formel $e^{i\theta}=\cos\theta+i\sin\theta$ (bruges i ODE'er); se [[Reference/Matematik/Trigonometriske identiteter|trigonometriske identiteter]].

**Ressourcer:**
- Ingen Jitty. bprp: [Rectangular to polar form of a complex number](https://www.youtube.com/watch?v=inNKD7-3qFM), [sqrt(i), the polar way](https://www.youtube.com/watch?v=Y7su8b8v0i0). Dr. Trefor Bazett: [The Geometric view of Complex Numbers](https://www.youtube.com/watch?v=HrvEkftPZpw), [Polar Form and nth roots](https://www.youtube.com/watch?v=25x6lsxHVpU). 3Blue1Brown: [e^(iπ) in 3.14 minutes](https://www.youtube.com/watch?v=v0YEaeIClKY).
- Paul's Online Notes: [Complex Numbers](https://tutorial.math.lamar.edu/Classes/Alg/ComplexNumbers.aspx).

### 3.2 Polynomier

- **Def.** Polynomium, grad, rod og multiplicitet.
- **Sætn.** Divisionsalgoritmen: $p(z)=q(z)(z-a)+r$; restsætningen $r=p(a)$ og faktorsætningen.
- **Sætn.** Algebraens fundamentalsætning: et polynomium af grad $n$ har $n$ komplekse rødder; reelle polynomier har komplekse rødder i par.
- **Opgavetype** rest af $p(Z)=Z^3-2Z^2-Z+7$ ved division med $Z+1$ (rest $=p(-1)=-1-2+1+7=5$).
- **Opgavetype** Faktoriser et polynomium efter at have gættet en rod.

**Ressourcer:**
- Ingen Jitty. The Organic Chemistry Tutor: [Remainder Theorem and Synthetic Division](https://www.youtube.com/watch?v=p1lSRAeEMR0), [Factor Theorem](https://www.youtube.com/watch?v=zAGP46nR6-0), [Fundamental Theorem of Algebra](https://www.youtube.com/watch?v=cAfRgqEOURw). Khan Academy: [Fundamental theorem of algebra](https://www.youtube.com/watch?v=d8-LO6FCna0).
- Paul's: [Dividing Polynomials](https://tutorial.math.lamar.edu/Classes/Alg/DividingPolynomials.aspx), [Zeroes/Roots of Polynomials](https://tutorial.math.lamar.edu/Classes/Alg/ZeroesOfPolynomials.aspx), [Factoring](https://tutorial.math.lamar.edu/Classes/Alg/Factoring.aspx).

**Mastery-checklist 3**

---

## 4. Lineære ligningssystemer

### 4.1 Gauss-elimination og generel løsning

- **Def.** Totalmatrix, rækkeoperationer, trappeform og reduceret trappeform.
- **Metode** Gauss-Jordan: bring til reduceret trappeform, aflæs pivotvariable og frie variable.
- **Sætn.** Et system har ingen, én eller uendelig mange løsninger; antal frie variable $=n-\operatorname{rang}$.
- **Opgavetype** "Bestem den generelle løsning" til $3x_1+2x_2+x_3=0$, $2x_1+x_2+x_4=0$, $x_3-x_4=1$ (løsning = partikulær løsning + $t\cdot$ retningsvektor).
- **Opgavetype** Afgør om systemet er konsistent og hvor mange parametre løsningen har.

**Ressourcer:**
- Ingen Jitty. Dr. Trefor Bazett: [The Gaussian Algorithm Visualized](https://www.youtube.com/watch?v=vhm1bPMAgyU), [Row Echelon Form and RREF](https://www.youtube.com/watch?v=W01H0LcVUdQ). The Organic Chemistry Tutor: [Gauss-Jordan Elimination](https://www.youtube.com/watch?v=eYSASx8_nyg). RGB mathematics: [Linear systems with free variables](https://www.youtube.com/watch?v=CF5MIQbhuNI). MIT OCW 18.06SC: [kursusside](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/) (problem sets med løsninger).

**Mastery-checklist 4**

---

## 5. Vektorrum: span, basis, dimension

**Se også:** [[Reference/Formelsamling/Vektorer|Vektorer]] (kun 2D/3D-geometri; faget kræver abstrakte vektorrum).

### 5.1 Lineær uafhængighed og span

- **Def.** Vektorrum over $\mathbb R$ eller $\mathbb C$; underrum.
- **Def.** Linearkombination, span, lineær uafhængighed.
- **Metode** Afgør uafhængighed/span ved rækkereduktion af matricen med vektorerne som søjler.
- **Opgavetype** ligger $x=(2,1,4,3)^T$ i $\operatorname{span}(u,v,w)$? (løs $[u\,v\,w\mid x]$).

**Ressourcer:**
- Ingen Jitty. 3Blue1Brown: [Linear combinations, span, and basis vectors](https://www.youtube.com/watch?v=k7RM-ot2NWY). Dr. Trefor Bazett: [Introducing Linear Combinations & Span](https://www.youtube.com/watch?v=WJlQzgS_itI), [Linear Dependence and Independence](https://www.youtube.com/watch?v=Bn547nOfs3w), [The Vector Space of Polynomials: Span, Independence, Basis](https://www.youtube.com/watch?v=SzZaQnzstfE).

### 5.2 Basis og dimension

- **Def.** Basis (uafhængig og udspænder); dimension; ordnet basis og koordinater.
- **Sætn.** Alle baser har samme antal vektorer; udtynd et frembringersystem til en basis.
- **Metode** Find en basis for $\operatorname{span}$ ved at tage pivotsøjlerne i den oprindelige matrix.
- **Opgavetype** "Find en ordnet basis for $\operatorname{span}_{\mathbb R}(u,v,w)$".
- **Metode** Polynomier $P_n$ med basis $(1,Z,\dots,Z^n)$ er et vektorrum.

**Ressourcer:**
- Dr. Trefor Bazett: [The Vector Space of Polynomials](https://www.youtube.com/watch?v=SzZaQnzstfE). MIT OCW: [Independence, Basis, and Dimension](https://www.youtube.com/watch?v=eeMJg4uI7o0).

**Mastery-checklist 5**

---

## 6. Lineære afbildninger, matricer og basisskift

### 6.1 Lineære afbildninger og deres matricer

- **Def.** Lineær afbildning $L:V\to W$; kerne og billede.
- **Sætn.** Dimensionssætningen: $\dim V=\dim\ker L+\dim\operatorname{im}L$.
- **Metode** Afbildningsmatrix $_\gamma[L]_\beta$: søjle $j$ er $L(\beta_j)$ udtrykt i $\gamma$.
- **Opgavetype** kend $_\gamma[L]_\beta$ for $L:P_2\to P_1$; find $L(1+Z+Z^2)$ ved at gange matricen på koordinatvektoren $(1,1,1)^T$.
- **Opgavetype** Find kerne og billede af en matrix.

**Ressourcer:**
- Ingen Jitty. 3Blue1Brown: [Linear transformations and matrices](https://www.youtube.com/watch?v=kYB8IZa5AuE), [Matrix multiplication as composition](https://www.youtube.com/watch?v=XkY2DOUCWMU), [Inverse matrices, column space and null space](https://www.youtube.com/watch?v=uQhTuRlWMxw). Dr. Trefor Bazett: [The Dimension Theorem (rank-nullity)](https://www.youtube.com/watch?v=vpl8EZwrqPk), [Null Space & Column Space](https://www.youtube.com/watch?v=YQRioQ1XUck). Khan Academy: [Transformation matrix with respect to a basis](https://www.youtube.com/watch?v=PiuhTj0zCf4).

### 6.2 Basisskift

- **Def.** Basisskiftematrix $_\gamma[\mathrm{id}]_\beta$ og dens invers $_\beta[\mathrm{id}]_\gamma$.
- **Sætn.** $_\gamma[L]_\gamma={}_\gamma[\mathrm{id}]_\beta\,{}_\beta[L]_\beta\,{}_\beta[\mathrm{id}]_\gamma$.
- **Metode** Med $\beta=(b_1,b_2,b_3)$ i standardkoordinater er $_\varepsilon[\mathrm{id}]_\beta=[b_1\,b_2\,b_3]$; inverter for den anden.
- **Opgavetype** find $_\varepsilon[\mathrm{id}]_\beta$, $_\beta[\mathrm{id}]_\varepsilon$ og $_\varepsilon[L]_\varepsilon$ når $_\beta[L]_\beta=\operatorname{diag}$-agtig matrix er givet.

**Ressourcer:**
- 3Blue1Brown: [Change of basis](https://www.youtube.com/watch?v=P2LTAUO1TdA). Professor Dave Explains: [Change of Basis](https://www.youtube.com/watch?v=HZa1RwFHgwU). Khan Academy: [Transformation matrix with respect to a basis](https://www.youtube.com/watch?v=PiuhTj0zCf4).

**Mastery-checklist 6**

---

## 7. Determinanter

**Se også:** [[Courses/Matematik 1A/Begreber|Begreber]] (Determinant).

### 7.1 Beregning og egenskaber

- **Def.** Determinant som signeret volumen/skalering; $\det A=0$ præcis når $A$ er singulær.
- **Metode** Kofaktorudvikling (Laplace) og Sarrus for 3x3; rækkeoperationer ændrer determinanten på kendte måder.
- **Sætn.** $\det(AB)=\det A\det B$ og $A$ invertibel $\iff\det A\neq0$.
- **Opgavetype** beregn $\det\begin{pmatrix}0&1&2\\-1&4&1\\1&1&2\end{pmatrix}$ (udvikl efter første række).

**Ressourcer:**
- Ingen Jitty. 3Blue1Brown: [The determinant](https://www.youtube.com/watch?v=Ip3X9LOh2dk). Dr. Trefor Bazett: [Using determinants to compute eigenvalues & eigenvectors](https://www.youtube.com/watch?v=LsZ-nNy0ZRs).

**Mastery-checklist 7**

---

## 8. Egenværdier og diagonalisering

### 8.1 Egenværdier og egenvektorer

- **Def.** $Av=\lambda v$, $v\neq0$; egenrum.
- **Metode** Karakterligning $\det(A-\lambda I)=0$; egenvektorer fra $\ker(A-\lambda I)$.
- **Metode** Komplekse egenværdier: egenvektorer i $\mathbb C^n$; konjugeret par for reelle matricer.
- **Opgavetype** $A=\begin{pmatrix}3&-2\\5&-3\end{pmatrix}$, $\lambda=i$; find en egenvektor (løs $(A-iI)v=0$).

**Ressourcer:**
- Ingen Jitty. 3Blue1Brown: [Eigenvectors and eigenvalues](https://www.youtube.com/watch?v=PFDu9oVAE-g). Dr. Trefor Bazett: [What eigenvalues and eigenvectors mean geometrically](https://www.youtube.com/watch?v=4wTHFmZPhT0), [COMPLEX Eigenvalues, Eigenvectors & Diagonalization (full example)](https://www.youtube.com/watch?v=FOoi8h47Tw4). Steve Brunton: [Eigenvalues and Eigenvectors](https://www.youtube.com/watch?v=ZSGrJBS_qtc).

### 8.2 Diagonalisering

- **Def.** $A$ diagonaliserbar $\iff$ der er en basis af egenvektorer; $D=Q^{-1}AQ$ med egenvektorer som søjler i $Q$.
- **Sætn.** $n$ forskellige egenværdier giver diagonaliserbarhed; geometrisk = algebraisk multiplicitet er kriteriet.
- **Metode** Potenser $A^k=QD^kQ^{-1}$.
- **Opgavetype** find diagonalmatrix $D$ og invertibel $Q$ så $D=Q^{-1}AQ$.

**Ressourcer:**
- Dr. Trefor Bazett: [Full Example: Diagonalizing a Matrix](https://www.youtube.com/watch?v=ieWyx2mlZyk), [How the Diagonalization Process Works](https://www.youtube.com/watch?v=nNwZA1X-C3c), [Visualizing Diagonalization & Eigenbases](https://www.youtube.com/watch?v=EJG6gBeVdfw), [Compute large powers via diagonalization](https://www.youtube.com/watch?v=Z8KBxf4C8kk). MIT OCW: [Diagonalizing a Matrix](https://www.youtube.com/watch?v=U8R54zOTVLw).

**Mastery-checklist 8**

---

## 9. Differentialligninger: 2. orden og systemer

### 9.1 Homogene 2. ordens ODE'er med konstante koefficienter

- **Def.** $af''+bf'+cf=0$; karakterligning $a\lambda^2+b\lambda+c=0$.
- **Metode** Rødder $\lambda_{1,2}$: forskellige reelle $\to c_1e^{\lambda_1t}+c_2e^{\lambda_2t}$; dobbelt $\to (c_1+c_2t)e^{\lambda t}$; komplekse $\alpha\pm i\beta\to e^{\alpha t}(c_1\cos\beta t+c_2\sin\beta t)$.
- **Opgavetype** karakterligning $3\lambda^2-6\lambda+15=0\Rightarrow\lambda=1\pm2i$; løsning $e^t\cos2t$.
- **Opgavetype** Verificér en given funktion ved at indsætte den i ligningen.

**Ressourcer:**
- ★ [Intro to Homogeneous Constant Coefficient DEs](https://www.youtube.com/watch?v=iYr-AFstbeo), ★ [Repeated Roots](https://www.youtube.com/watch?v=tParkLxuLmo), ★ [What Even is the Solution to a DE?](https://www.youtube.com/watch?v=HS77_niA_Q4). bprp: [Auxiliary equations with complex roots](https://www.youtube.com/watch?v=u-eQaef1EWw). Dr. Trefor Bazett: [Real/Repeated/Complex pair](https://www.youtube.com/watch?v=r8Uk4tbuxVE).
- Paul's: [Complex Roots](https://tutorial.math.lamar.edu/Classes/DE/ComplexRoots.aspx).

### 9.2 Systemer $\mathbf f'=A\mathbf f$

- **Metode** Egenværdimetoden: $\mathbf f(t)=\sum c_ie^{\lambda_it}v_i$; $c_i$ fra begyndelsesværdien (opg. via $Qc=\mathbf f(0)$).
- **Metode** Øvre trekantsmatrix: egenværdier ligger på diagonalen (fx $A=\begin{pmatrix}-1&2\\0&-2\end{pmatrix}$, egenværdier $-1,-2$).
- **Opgavetype** find løsningen med $\mathbf f(0)=(3,4)^T$ ved at vælge mellem syv kandidater (indsæt $t=0$ og tjek ODE'en).
- **Metode** Eliminér kandidater: løsningen skal have rette begyndelsesværdi og rette eksponenter.

**Ressourcer:**
- Ingen Jitty. Dr. Trefor Bazett: [Systems of DEs, Part 1: Eigenvalue Method](https://www.youtube.com/watch?v=aTMNQtzU0rU). MIT OCW 18.03SC: [Linear Systems: Matrix Methods](https://www.youtube.com/watch?v=YUjdyKhWt6E). 3Blue1Brown: [How (and why) to raise e to the power of a matrix](https://www.youtube.com/watch?v=O85OWBJ2ayo) (til dem der vil have eksponentialmatrix).
- Paul's: [Real Eigenvalues](https://tutorial.math.lamar.edu/Classes/DE/RealEigenvalues.aspx), [Complex Eigenvalues](https://tutorial.math.lamar.edu/Classes/DE/ComplexEigenvalues.aspx).

**Mastery-checklist 9**

---

## Links

- [[Matematik 1A]]
- [[Courses/Matematik 1A/Begreber|Begreber]]
- [[Study-Roadmap|Studieoversigt]]
- [[Courses/Differential Equations and Infinite Series/Speedrun Map|Speedrun Map: Differentialligninger og uendelige rækker]]
- [[Courses/Introduction to Numerical Algorithms/Speedrun Map|Speedrun Map: Numeriske algoritmer]]
