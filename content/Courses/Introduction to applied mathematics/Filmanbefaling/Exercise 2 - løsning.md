---
publish: true
title: "02525 Filmanbefaling: Exercise 2 (uge 2), løsning"
course: Introduction to applied mathematics
type: aflevering
tags:
  - applied-math
  - filmanbefaling
  - aflevering
---

# Exercise 2 (uge 2): løsning

Opgaven er `Ex2.pdf` fra Projekt 1 "Filmanbefaling". Vi er en gruppe på 6 personer, der sammen vælger 6 film. Hver person skjuler én af sine egne ratings (sin testfilm, Movie X) og prøver at prædiktere den tilbage fra de andres ratings. Til sidst tjekker vi, hvilket similaritetsmål og hvilken prædiktionsmetode der rammer tættest på den sande rating.

Kæden er den samme tre trin hver gang:

> Ratingmatrix **R** -> similaritetsmatrix **S** -> prædiktioner for den skjulte film.

Alle tal herunder kommer fra vores notebook `collab_filtering_ex2.ipynb` (Exercise 1 øverst i filen er en separat øvelse og hører ikke med her). Formlerne står i [[Courses/Introduction to applied mathematics/Filmanbefaling/Teori - collaborative filtering|teorinoten]].

## Gruppen og data

6 personer, 6 film. Rækker er personer, søjler er film. Det er facit, ratingmatricen **R**.

| Person | Forrest Gump | Inception | Star Wars V | Interstellar | Lion King | Django |
| --- | --- | --- | --- | --- | --- | --- |
| Valentin | 5 | 4 | 5 | 4 | 3 | 4 |
| Tobias | 3 | 3 | 4 | 4 | 3 | 4 |
| Dagmar | 3 | 4 | 4 | 4 | 5 | 4 |
| Thor | 5 | 3 | 3 | 5 | 3 | 5 |
| Alvin | 5 | 5 | 2 | 5 | 4 | 5 |
| Valdemar | 3 | 4 | 4 | 5 | 5 | 3 |

Hver person skjuler én af sine egne ratings (sin Movie X). Vi lægger den skjulte rating på diagonalen, så person $i$ skjuler film $i$:

| Person | Skjult film (Movie X) | Sand rating |
| --- | --- | --- |
| Valentin | Forrest Gump | 5 |
| Tobias | Inception | 3 |
| Dagmar | Star Wars V | 4 |
| Thor | Interstellar | 5 |
| Alvin | Lion King | 4 |
| Valdemar | Django | 3 |

Fordi den skjulte film er forskellig fra person til person, beregner hver person sin egen similaritetsmatrix på sine egne 5 tilbageværende film. Det er derfor, opgaven giver hver person sit eget $S_{\text{Euclidean},i}$ og $S_{\text{Pearson},i}$.

## Metoderne (hvad hver del gør)

### Ratingmatrix R

En $N \times M$ matrix. $N$ brugere, $M$ film. Indgang $R_{a,i}$ er bruger $a$'s rating af film $i$ på en skala fra 1 til 5. En skjult rating står tom. Hver bruger er bare en vektor af sine ratings, og hele metoden bygger på at sammenligne de vektorer.

### Euklidisk similaritet

Den rette linjes afstand mellem to ratingvektorer, lavet om til en similaritet.

$$D_{\text{Euclidean}}(a,b) = \sqrt{\sum_{i=1}^{M}(R_{a,i} - R_{b,i})^2}, \qquad S_{\text{Euclidean}}(a,b) = \frac{1}{1 + D_{\text{Euclidean}}(a,b)}$$

Afstanden går fra 0 til uendelig, så vi inverterer den. Det ekstra $1$ i nævneren forhindrer division med nul, når to personer har bedømt alt ens. Lille afstand betyder tætte ratings, altså similaritet tæt på 1. Dette mål er **altid positivt** (mellem 0 og 1). Det reagerer på det rå talgab, så to personer med samme smag, men på hver sin skala (en gavmild, en streng), ser mindre ens ud, end de er.

### Pearson-similaritet

Korrelation mellem to ratingvektorer. Den spørger, hvor godt de to sæt ratings ligger på en ret linje, efter at hver person er centreret om sit eget gennemsnit.

$$S_{\text{Pearson}}(a,b) = \frac{\sum_{i=1}^{M}(R_{a,i} - \bar R_a)(R_{b,i} - \bar R_b)}{\sqrt{\sum_{i=1}^{M}(R_{a,i} - \bar R_a)^2}\;\sqrt{\sum_{i=1}^{M}(R_{b,i} - \bar R_b)^2}}$$

Det er kovariansen af de to vektorer divideret med produktet af deres standardafvigelser. Værdien går fra -1 til +1. +1 betyder, at de følges perfekt ad, 0 betyder ingen lineær sammenhæng, -1 betyder, at de trækker hver sin vej. Fordi den trækker hver persons gennemsnit fra først, fanger den personer med samme smag, selv om den ene bedømmer højt og den anden lavt. Prisen er, at den **kan blive negativ**, og det betyder meget i opgave 6.

> [!note] Manhattan-similaritet
> Teorinoten definerer også et tredje mål, Manhattan (l1): $S = 1 / (1 + \sum|R_{a,i} - R_{b,i}|)$. Vi brugte den ikke i ex2; opgaven beder kun om euklidisk og Pearson.

### k nærmeste naboer

For den person, vi prædikterer, tager vi deres række i similaritetsmatricen, ignorerer personen selv og beholder de $k$ personer med højest similaritet. I ex2 bruger vi $k = 3$. Disse 3 naboer og deres ratings af den skjulte film er det, prædiktionen bygger på.

### Prædiktionsmetoder

Lad $N$ være de top 3 naboer til person $a$, og $s$ similariteten.

**Gennemsnit.** Simpelt gennemsnit af naboernes ratings. Behandler alle 3 naboer lige vigtigt.

$$P_{\text{avg}}(a,m) = \frac{1}{k}\sum_{b \in N} R_{b,m}$$

**Vægtet gennemsnit.** Hver nabos rating tæller i forhold til, hvor lignende den er. Vægtene er similariteterne, normeret så de summer til 1.

$$P_{\text{wavg}}(a,m) = \sum_{b \in N} w_{a,b} R_{b,m}, \qquad w_{a,b} = \frac{s_{a,b}}{\sum_{b' \in N} s_{a,b'}}$$

**Vægtet gennemsnit, korrigeret.** Retter for, at nogle bedømmer højt og andre lavt. Start fra person $a$'s eget gennemsnit, og læg så det vægtede beløb til, som hver nabo bedømte filmen over eller under sit eget gennemsnit.

$$P_{\text{wavg-corrected}}(a,m) = \bar R_a + \sum_{b \in N} w_{a,b}(R_{b,m} - \bar R_b)$$

### Mean absolute error (MAE)

Sådan bedømmer vi en prædiktionsmetode. Gennemsnitlig størrelse af gabet mellem prædikteret og sand rating. Lavere er bedre.

$$\mathrm{MAE} = \frac{1}{NM}\sum_{i}\sum_{j}|P_{i,j} - R_{i,j}|$$

Da kun de skjulte indgange prædikteres, løber summen over dem. Nogle steder nævner vi også MSE (mean squared error), som kvadrerer gabet og derfor straffer store fejl hårdere.

## De seks opgaver, med vores svar

### Opgave 1: byg facit R

Gjort. Den $6 \times 6$ matrix ovenfor.

### Opgave 2: hver person laver R_person_i ved at tømme én indgang

Gjort. Hver person tømmer kun sin egen Movie X (diagonalen). Alt andet i deres matrix står som i R.

### Opgave 3: hver person beregner sin euklidiske og sin Pearson-similaritetsmatrix

Gjort. Beregnet på hver persons 5 tilbageværende film, så hver person har sin egen $S$. De euklidiske værdier bliver alle positive. Flere Pearson-værdier bliver negative, og det er det første tegn på problemet i opgave 6.

### Opgave 4: top 3 naboer per person

**Euklidisk (Tabel 1).** Hver celle er nabo, similaritet, deres rating af den skjulte film.

| Person | Nabo 1 | Nabo 2 | Nabo 3 |
| --- | --- | --- | --- |
| Valentin | Tobias, 0.414, r3 | Dagmar, 0.309, r3 | Thor, 0.274, r5 |
| Tobias | Dagmar, 0.333, r4 | Valentin, 0.309, r4 | Valdemar, 0.290, r4 |
| Dagmar | Valdemar, 0.414, r4 | Tobias, 0.309, r4 | Valentin, 0.261, r5 |
| Thor | Valentin, 0.290, r4 | Tobias, 0.290, r4 | Alvin, 0.290, r5 |
| Alvin | Thor, 0.309, r3 | Dagmar, 0.232, r5 | Valentin, 0.224, r3 |
| Valdemar | Dagmar, 0.500, r4 | Tobias, 0.290, r4 | Valentin, 0.240, r4 |

**Pearson (Tabel 2).**

| Person | Nabo 1 | Nabo 2 | Nabo 3 |
| --- | --- | --- | --- |
| Valentin | Tobias, 0.645, r3 | Thor, 0.000, r5 | Valdemar, -0.423, r3 |
| Tobias | Valentin, 0.218, r4 | Thor, 0.167, r3 | Dagmar, 0.000, r4 |
| Dagmar | Valdemar, 0.707, r4 | Tobias, 0.000, r4 | Thor, -0.645, r3 |
| Thor | Alvin, 0.560, r5 | Valentin, 0.327, r4 | Tobias, 0.167, r4 |
| Alvin | Thor, 0.612, r3 | Valdemar, -0.134, r5 | Dagmar, -0.250, r5 |
| Valdemar | Dagmar, 0.845, r4 | Tobias, 0.327, r4 | Alvin, -0.046, r5 |

Læg mærke til, hvor ofte en Pearson top 3 allerede indeholder et nul eller en negativ similaritet. Med kun 6 personer er der ikke nok stærke positive match til at fylde 3 pladser.

### Opgave 5: de tre prædiktioner per person

Seks prædiktioner per person, én per (mål, metode).

**Euklidiske prædiktioner**

| Person | Sand | Gennemsnit | Vægtet | Vægtet korrigeret |
| --- | --- | --- | --- | --- |
| Valentin | 5 | 3.667 | 3.550 | 3.758 |
| Tobias | 3 | 4.000 | 4.000 | 3.545 |
| Dagmar | 4 | 4.333 | 4.265 | 4.378 |
| Thor | 5 | 4.333 | 4.333 | 4.133 |
| Alvin | 4 | 3.667 | 3.606 | 3.957 |
| Valdemar | 3 | 4.000 | 4.000 | 4.302 |

**Pearson-prædiktioner**

| Person | Sand | Gennemsnit | Vægtet | Vægtet korrigeret |
| --- | --- | --- | --- | --- |
| Valentin | 5 | 3.667 | 3.000 | 4.448 |
| Tobias | 3 | 3.667 | 3.567 | 3.072 |
| Dagmar | 4 | 3.667 | 14.477 | 14.477 |
| Thor | 5 | 4.333 | 4.531 | 4.182 |
| Alvin | 4 | 4.333 | -0.354 | 0.046 |
| Valdemar | 3 | 4.333 | 3.959 | 4.318 |

Dagmars og Alvins Pearson-vægtede tal er tydeligt i stykker (14.48 og -0.35 på en skala fra 1 til 5). Se forbehold-afsnittet for hvorfor.

### Opgave 6: hvilken kombination er tættest

**Bedste stabile kombination per person** (de i-stykker Pearson-værdier ignoreret):

| Person | Bedste kombination | Prædiktion | Sand | Fejl |
| --- | --- | --- | --- | --- |
| Valentin | Pearson, vægtet korrigeret | 4.448 | 5 | 0.552 |
| Tobias | Pearson, vægtet korrigeret | 3.072 | 3 | 0.072 |
| Dagmar | Euklidisk, vægtet | 4.265 | 4 | 0.265 |
| Thor | Pearson, vægtet | 4.531 | 5 | 0.469 |
| Alvin | Euklidisk, vægtet korrigeret | 3.957 | 4 | 0.043 |
| Valdemar | Pearson, vægtet | 3.959 | 3 | 0.959 |

**Mean absolute error over hele gruppen**, per kombination:

| Kombination | MAE |
| --- | --- |
| Euklidisk, vægtet korrigeret | 0.729 |
| Euklidisk, gennemsnit | 0.778 |
| Pearson, gennemsnit | 0.778 |
| Euklidisk, vægtet | 0.796 |
| Pearson, vægtet korrigeret | 2.865 |
| Pearson, vægtet | 3.138 |

**Vores konklusion.** På denne gruppe er den euklidiske naboskare den, man kan stole på. Euklidisk vægtet korrigeret har den laveste stabile fejl (MAE 0.729), og de simple gennemsnit ligger lige bag. Grunden er enkel: euklidisk similaritet er altid positiv, så dens vægtede formler opfører sig pænt. De to Pearson-vægtede metoder eksploderer og kan ikke bruges, som de er beregnet.

Med kun 6 personer og 6 film bliver ingen metode skarp. Datasættet er for lille til at fange, hvordan nogen egentlig bedømmer.

## Hvad mangler eller skal rettes i ex2

> [!warning] Pearsons vægtede prædiktioner er i stykker, ikke bare unøjagtige
> For Dagmar bliver Pearson vægtet og vægtet korrigeret til 14.48, og for Alvin bliver de -0.35 og 0.05. De ligger uden for skalaen 1 til 5, så det er fejl, ikke dårlige gæt.
>
> **Årsag:** de 3 nærmeste Pearson-naboer indeholder negative similariteter, der næsten ophæver de positive. De vægtede formler dividerer med summen af similariteter $\sum s$, og når den sum er tæt på nul, eksploderer kvotienten.
>
> **Fix før man stoler på Pearson vægtet:** divider med $\sum|s|$ i stedet for $\sum s$, eller drop naboer med negativ similaritet, eller brug flere end 3 naboer, så de negative ikke dominerer.

- **Koden og rapportudkastet er uenige om opgave 6.** Notebooken (rå formel) gør euklidisk vægtet korrigeret til det bedste stabile valg. Gruppens rapportudkast brugte en renset Pearson og konkluderede Pearson vægtet korrigeret som bedst (MAE 0.730). De to skal stemmes af, så teksten passer med koden. Bestem hvilken Pearson-håndtering der er den officielle, og brug ét sæt tal overalt.
- **Opgave 6's diskussion kan styrkes.** Det er værd at skrive klart i rapporten, hvorfor euklidisk forbliver sikker (altid positiv), og Pearson kan gå i stykker (går negativ på et lille datasæt), med Dagmar og Alvin som de gennemregnede eksempler.
- Diskussionsspørgsmålene i det længere rapportudkast (Pearson vs euklidisk i teorien, item-based vs user-based, top 50 IMDB) hører **ikke** til ex2. De hører til slutrapporten, så de er uden for denne note.

## Links

- [[Courses/Introduction to applied mathematics/Filmanbefaling/Teori - collaborative filtering|Teori]]
- [[Courses/Introduction to applied mathematics/Filmanbefaling/Exercise 1 - løsning|Exercise 1, løsning]]
- [[Courses/Introduction to applied mathematics/Filmanbefaling/User-user handout - gennemregnet|User-user handout, gennemregnet]]
- [[Courses/Introduction to applied mathematics/Uger/Uge 12 - Filmanbefaling, del 2|Uge 12]]
