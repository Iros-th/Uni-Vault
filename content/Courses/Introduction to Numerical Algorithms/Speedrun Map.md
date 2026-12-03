---
publish: true
title: Speedrun Map (Introduction to Numerical Algorithms)
course: Introduction to Numerical Algorithms
type: reference
tags:
  - numerical-algorithms
  - speedrun
  - studieplan
---

# Speedrun Map: Introduction to Numerical Algorithms

Kursus 02601 Introduktion til numeriske algoritmer (5 ECTS). Kursusindholdet i kursusbasen: approksimationer og afrundingsfejl, lineære ligningssystemer, interpolation, numerisk kvadratur, nulpunktsbestemmelse, lineær datafitting og sædvanlige differentialligninger, implementeret i Python. Lærebog: Cheney og Kincaid, *Numerical Mathematics and Computing*, 7. udgave.

Emnerne står i den rækkefølge, der bygger bedst oven på hinanden. Hvert hovedemne har delemner, begreber og ressourcer. Se [[Courses/Introduction to Numerical Algorithms/Begreber|Begreber]] og [[Self-Tests/Numerical Algorithms Test|Numerical Algorithms Test]].

Ressourcer: Jeffrey Chasnov (HKUST), *Numerical Methods for Engineers* (videoserie i kursusrækkefølge), blackpenredpen (bprp) og Steve Brunton. Supplement: MIT OCW [18.330 Introduction to Numerical Analysis](https://ocw.mit.edu/courses/18-330-introduction-to-numerical-analysis-spring-2012/) og [18.06SC Linear Algebra](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/).

Forudsætninger: [[Courses/Matematik 1A/Speedrun Map|Matematik 1A]] (lineære systemer) og [[Courses/Differential Equations and Infinite Series/Speedrun Map|Differentialligninger og uendelige rækker]] (Taylor, ODE'er). Metoderne implementeres i Python, se [[Courses/Programming/Programming|Programming]] og [[Formelsamling/Programmering|Formelsamling: Programmering]].

## Oversigt

| # | Hovedemne |
| --- | --- |
| 1 | Tal, fejl og flydende tal |
| 2 | Løsning af ikke-lineære ligninger (rodfinding) |
| 3 | Lineære systemer: Gauss, LU, pivotering |
| 4 | Kondition, stabilitet og følsomhedsanalyse |
| 5 | Interpolation |
| 6 | Mindste kvadraters metode og datafitting |
| 7 | Numerisk differentiation og integration |
| 8 | Differentialligninger: Euler og Runge-Kutta |

## 1. Tal, fejl og flydende tal

**Se også:** [[Courses/Introduction to Numerical Algorithms/Begreber|Begreber]] (Floating point, Rounding error, Absolute/relative error).

### 1.1 Flydende tal og afrundingsfejl

- **Def.** Flydende tal (IEEE 754 double: 1 fortegn, 11 eksponent, 52 mantisse); maskinepsilon $\epsilon\approx2.2\cdot10^{-16}$.
- **Sætn.** Afrundingsfejl: $\mathrm{fl}(x)=x(1+\delta)$, $|\delta|\le\epsilon/2$; derfor $0.1+0.2\neq0.3$.
- **Opgavetype** Forklar hvorfor $0.1+0.2\neq0.3$ og beregn maskinepsilon i Python.
- **Opgavetype** Find mindste/største repræsenterbare tal for en given præcision.

**Ressourcer:**
- Chasnov: [Double Precision](https://www.youtube.com/watch?v=3RTbnzHtf7Q). Computerphile: [Floating Point Numbers](https://www.youtube.com/watch?v=PZRI1IfStY0). Chad M. Topaz: [Floating Point Representation and Rounding Error](https://www.youtube.com/watch?v=wbxSTxhTmrs).

### 1.2 Fejlmål og katastrofal udslettelse

- **Def.** Absolut fejl $|x-\hat x|$ og relativ fejl $|x-\hat x|/|x|$.
- **Metode** Undgå subtraktion af næsten ens tal; omskriv fx $\sqrt{x+1}-\sqrt x$ til $1/(\sqrt{x+1}+\sqrt x)$.
- **Def.** Afkortningsfejl (truncation) mod afrundingsfejl; algoritmens orden $O(h^p)$.
- **Opgavetype** Beregn begge fejltyper og forklar hvilken der dominerer.

**Ressourcer:**
- Chasnov: [Double Precision](https://www.youtube.com/watch?v=3RTbnzHtf7Q). Jaisohn Kim: [Roundoff and Truncation Errors](https://www.youtube.com/watch?v=b1CFNSR3f40).

**Mastery-checklist 1**

---

## 2. Løsning af ikke-lineære ligninger (rodfinding)

**Se også:** [[Courses/Introduction to Numerical Algorithms/Begreber|Begreber]] (Iteration, Convergence rate, Newton's method).

### 2.1 Bisektion

- **Def.** Skæringssætningen: $f(a)f(b)<0$ giver en rod i $[a,b]$.
- **Metode** Halvér intervallet; fejl $\le(b-a)/2^n$, så antal skridt til tolerance $\epsilon$ er $\lceil\log_2((b-a)/\epsilon)\rceil$.
- **Opgavetype** Udfør 4 skridt i hånden og angiv fejlgrænse (lineær konvergens).

**Ressourcer:**
- Chasnov: [Bisection Method](https://www.youtube.com/watch?v=mzQFGOvH-mk). ExamSolutions: [How to locate a root, Bisection](https://www.youtube.com/watch?v=OzFuihxtbtA).

### 2.2 Newtons metode og sekant

- **Sætn.** Newton: $x_{n+1}=x_n-f(x_n)/f'(x_n)$; kvadratisk konvergens nær simpel rod ([[Self-Tests/Numerical Algorithms Test|selvtest]]).
- **Metode** Sekantmetoden erstatter $f'$ med differenskvotient; ordenen er ca. 1.618.
- **Def.** Konvergensorden $p$: $|e_{n+1}|\approx C|e_n|^p$; lineær, superlineær, kvadratisk.
- **Opgavetype** Udfør 3 Newton-iterationer; forklar hvorfor metoden kan fejle ($f'\approx0$, dårlig startværdi, multipel rod).
- **Opgavetype** Beregn $\sqrt a$ med Newton (babylonsk metode).

**Ressourcer:**
- bprp: [Newton's method (introduction & example)](https://www.youtube.com/watch?v=iVOsU4tnouk), [Square Root of 2, Newton's method vs Euler's method](https://www.youtube.com/watch?v=R3G8aJaMngw). Chasnov: [Newton's Method](https://www.youtube.com/watch?v=cf_NK7NlWrs), [Secant Method](https://www.youtube.com/watch?v=Zz8AYQ8c5-U), [Order of Convergence](https://www.youtube.com/watch?v=dHQVQG8NqR8), [Convergence of Newton's Method](https://www.youtube.com/watch?v=IPP1p0NKdeo).

### 2.3 Fikseringspunkt og systemer af ligninger

- **Sætn.** Fikseringspunktsætningen: $x=g(x)$ konvergerer hvis $|g'|<1$ nær fikseringspunktet.
- **Metode** Newton for systemer: $J(x_n)\Delta x=-F(x_n)$ (en lineær løsning pr. skridt, se emne 3).
- **Opgavetype** Skriv $f(x)=0$ om til $x=g(x)$ og afgør konvergens.

**Ressourcer:**
- Oscar Veliz: [Fixed Point Iteration](https://www.youtube.com/watch?v=OLqdJMjzib8). Chasnov: [Systems of Nonlinear Equations](https://www.youtube.com/watch?v=wrQA1_nei7w).

**Mastery-checklist 2**

---

## 3. Lineære systemer: Gauss, LU og pivotering

Kerne i alle numeriske kurser og bruges i resten af faget (interpolation, mindste kvadrater, ODE'er). Forudsætter [[Courses/Matematik 1A/Speedrun Map|Matematik 1A emne 4]].

### 3.1 Gauss-elimination og pivotering

- **Def.** Fremadelimination og tilbagesubstitution.
- **Metode** Delvis pivotering: byt rækker så pivot er størst i absolut værdi, for at undgå stor vækst i fejl.
- **Sætn.** Gauss kræver ca. $\tfrac23n^3$ flops; tilbagesubstitution $n^2$.
- **Opgavetype** Løs et 3x3-system i hånden med og uden pivotering og sammenlign.

**Ressourcer:**
- Chasnov: [Gaussian Elimination without Pivoting](https://www.youtube.com/watch?v=S5dL9xOj0lU), [Gaussian Elimination with Partial Pivoting](https://www.youtube.com/watch?v=WU3tSs5q1MM), [Operation Counts](https://www.youtube.com/watch?v=WLqtv-fr0R4).

### 3.2 LU-faktorisering

- **Def.** $A=LU$ (evt. $PA=LU$); $L$ nedre trekant med 1-taller, $U$ øvre trekant.
- **Metode** Løs $Ax=b$ via $Ly=b$, $Ux=y$; én faktorisering kan genbruges til mange højresider.
- **Opgavetype** Beregn $L$ og $U$ for en given matrix og løs et system.

**Ressourcer:**
- Chasnov: [LU Decomposition with Partial Pivoting](https://www.youtube.com/watch?v=WgaFycuL8z0), [LU decomposition (Matrix Algebra)](https://www.youtube.com/watch?v=j48z_nY-oB8). The Bright Side of Mathematics: [LU Decomposition, an example calculation](https://www.youtube.com/watch?v=BFYFkn-eOQk).

**Mastery-checklist 3**

---

## 4. Kondition, stabilitet og følsomhedsanalyse

**Se også:** [[Courses/Introduction to Numerical Algorithms/Begreber|Begreber]] (Stability, Big-O).

### 4.1 Kondition og stabilitet

- **Def.** Kondition af problem: $\kappa(A)=\|A\|\|A^{-1}\|$; relativ fejl i løsning kan blive $\kappa$ gange fejlen i data.
- **Def.** Stabil algoritme: små input- og afrundingsfejl forbliver små; skelne mellem problemets kondition og algoritmens stabilitet.
- **Opgavetype** Beregn $\kappa(A)$ i en norm og vurder tabte cifre ($\approx\log_{10}\kappa$).

**Ressourcer:**
- Chad M. Topaz: [Condition Number](https://www.youtube.com/watch?v=BVM3NAt6QoM). Blake Tabian: [Matrix Condition Number and Matrix Norms](https://www.youtube.com/watch?v=GDYmWtWWtNQ).

### 4.2 Følsomhedsanalyse og effektivitet

- **Def.** Følsomhedsanalyse: undersøg hvor meget løsningen ændres, når en parameter eller en inddata ændres lidt. Relativ kondition af en funktion: $\kappa_f(x)=\left|\frac{x f'(x)}{f(x)}\right|$, så $\frac{|\Delta f|}{|f|}\approx\kappa_f(x)\frac{|\Delta x|}{|x|}$.
- **Metode** Perturbér inddata, fx $b\to b+\delta b$ i $Ax=b$, og sammenlign den relative ændring i $x$ med grænsen $\frac{\|\delta x\|}{\|x\|}\le\kappa(A)\frac{\|\delta b\|}{\|b\|}$.
- **Def.** Effektivitet måles i antal flops som funktion af $n$ (Big-O, se [[Courses/Introduction to Numerical Algorithms/Begreber|Begreber: Big-O]]); nøjagtighed måles i fejlens orden $O(h^p)$. Metoder sammenlignes på begge.
- **Opgavetype** Sammenlign to metoder til samme problem med hensyn til flops og opnået fejl.

**Mastery-checklist 4**

---

## 5. Interpolation

**Se også:** [[Courses/Introduction to Numerical Algorithms/Begreber|Begreber]] (Interpolation).

### 5.1 Polynomiel interpolation

- **Sætn.** Gennem $n+1$ punkter går netop ét polynomium af grad $\le n$.
- **Metode** Lagrange-form $p(x)=\sum y_i\ell_i(x)$ og Newtons delte differenser; Vandermonde-systemet (emne 3).
- **Sætn.** Fejlformel: $f(x)-p(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}\prod(x-x_i)$.
- **Opgavetype** Opstil interpolationspolynomium gennem 3-4 punkter og estimér fejlen.

**Ressourcer:**
- Chasnov: [Interpolation](https://www.youtube.com/watch?v=RpxoN9-i7Jc). Dr. Will Wood: [Lagrange Interpolation](https://www.youtube.com/watch?v=bzp_q7NDdd4).

### 5.2 Splines

- **Def.** Kubisk spline: stykkevis polynomium med kontinuerlig $f,f',f''$; randbetingelser (naturlig).
- **Metode** Opstil og løs det tridiagonale system for andenafledede.
- **Opgavetype** Beskriv forskellen mellem global polynomiel og stykkevis interpolation.

**Ressourcer:**
- Chasnov: [Cubic Spline Interpolation (Part A)](https://www.youtube.com/watch?v=LaolbjAzZvg), [(Part B)](https://www.youtube.com/watch?v=4VpE9Tbie14). Toby Driscoll: [FNC 5.3 Cubic spline interpolation](https://www.youtube.com/watch?v=oiU-y4vxoMc).

**Mastery-checklist 5**

---

## 6. Mindste kvadraters metode og datafitting

Knytter til [[Courses/Matematik 1A/Speedrun Map|lineær algebra]].

### 6.1 Normalligninger

- **Def.** Mindste kvadraters løsning minimerer $\|Ax-b\|_2$.
- **Sætn.** Normalligningerne $A^TAx=A^Tb$; løsning er projektionen af $b$ på søjlerummet.
- **Metode** Fit en ret linje eller polynomium til data; QR er mere stabil end normalligninger (konditionstal i anden).
- **Opgavetype** Fit $y=a+bx$ til 5-10 punkter og beregn residualet.

**Ressourcer:**
- Chasnov: [Least squares using matrices](https://www.youtube.com/watch?v=RlQBEhLhM8Y), [Normal equation solution of the least-squares problem](https://www.youtube.com/watch?v=WABC6wmuLOk).

**Mastery-checklist 6**

---

## 7. Numerisk differentiation og integration

**Se også:** [[Reference/Formelsamling/Integralregning|Integralregning]], [[Reference/Formelsamling/Differentialregning|Differentialregning]].

### 7.1 Numerisk differentiation

- **Metode** Fremad, bagud og centrale differenser: $f'(x)\approx\frac{f(x+h)-f(x)}{h}$ (orden 1), $\frac{f(x+h)-f(x-h)}{2h}$ (orden 2).
- **Sætn.** Total fejl = afkortningsfejl $O(h^p)$ + afrundingsfejl $\epsilon/h$; optimalt $h$ findes (emne 1).
- **Opgavetype** Udled differensformlen med Taylor og beregn ordenen empirisk.

**Ressourcer:**
- Chasnov: [Central Difference Approximation](https://www.youtube.com/watch?v=Tfo12ylAMso). Steve Brunton: [Numerical Differentiation with Finite Difference Derivatives](https://www.youtube.com/watch?v=9fGaTU1-f-0).

### 7.2 Numerisk integration

- **Metode** Midtpunkt-, trapez- og Simpsons regel, også sammensat; fejl $O(h^2)$ for trapez, $O(h^4)$ for Simpson ([[Self-Tests/Numerical Algorithms Test|selvtest]]).
- **Metode** Gauss-kvadratur: knuder og vægte vælges så polynomier af høj grad integreres eksakt.
- **Opgavetype** Beregn $\int_0^1 e^{-x^2}dx$ med trapez og Simpson for $n=4$ og estimér fejlen.

**Ressourcer:**
- bprp: [Midpoint, trapezoidal and Simpson's rule (which is best?)](https://www.youtube.com/watch?v=pdvYOgZiaP8). Chasnov: [Simpson's Rule](https://www.youtube.com/watch?v=Z6-W6AXqFFs), [Composite Quadrature Rules](https://www.youtube.com/watch?v=6x28YeHIkc4), [Gaussian Quadrature](https://www.youtube.com/watch?v=w2xjlPwYock).

**Mastery-checklist 7**

---

## 8. Differentialligninger: Euler og Runge-Kutta

Forudsætter [[Courses/Differential Equations and Infinite Series/Speedrun Map|ODE-grundlaget]] og Jitty's [Differential Equations](https://www.youtube.com/playlist?list=PLlIjCL-XnH1dQj6BLHj7Oa8M9EtQ1BH0J). Formler: [[Reference/Formelsamling/Differentialligninger|Differentialligninger]].

### 8.1 Euler og forbedret Euler

- **Metode** Eulers metode: $y_{n+1}=y_n+hf(t_n,y_n)$; global fejl $O(h)$, lokal $O(h^2)$.
- **Metode** Modificeret Euler (Heun/midtpunkt): orden 2.
- **Opgavetype** Tag 3 Euler-skridt og sammenlign med eksakt løsning; vis fejlen halveres når $h$ halveres.

**Ressourcer:**
- Chasnov: [Euler method](https://www.youtube.com/watch?v=WMQ2Cac4sqw), [Modified Euler Method](https://www.youtube.com/watch?v=d3sZa3T2TJw). Paul's: [Euler's Method](https://tutorial.math.lamar.edu/Classes/DE/EulersMethod.aspx).

### 8.2 Runge-Kutta, systemer og stabilitet

- **Metode** Klassisk RK4: fire kald til $f$ pr. skridt; global orden 4.
- **Metode** Højere-ordens ODE'er og systemer: omskriv til et 1. ordens system (se [[Courses/Differential Equations and Infinite Series/Speedrun Map|DE emne 3]]).
- **Def.** Stabilitet: for $y'=\lambda y$ kræver eksplicit Euler $|1+h\lambda|\le1$; stive problemer.
- **Opgavetype** Vælg skridtlængde så Euler er stabil for $y'=-50y$.

**Ressourcer:**
- Chasnov: [Runge Kutta Methods](https://www.youtube.com/watch?v=C4UymmEi3Kw), [Second-order Runge Kutta methods](https://www.youtube.com/watch?v=wIiCaSzMJFw), [Higher-order ODEs and Systems](https://www.youtube.com/watch?v=wu1sS1g5ivs), [Adaptive Runge-Kutta Methods](https://www.youtube.com/watch?v=6bCBXvsD7gw).

**Mastery-checklist 8**

---

## Links

- [[Introduction to Numerical Algorithms]]
- [[Courses/Introduction to Numerical Algorithms/Begreber|Begreber]]
- [[Study-Roadmap|Studieoversigt]]
- [[Courses/Matematik 1A/Speedrun Map|Speedrun Map: Matematik 1A]]
- [[Courses/Differential Equations and Infinite Series/Speedrun Map|Speedrun Map: Differentialligninger og uendelige rækker]]
