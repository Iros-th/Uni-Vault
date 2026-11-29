---
publish: true
title: "02525 Filmanbefaling: Projekt 1, rapport"
course: Introduction to applied mathematics
type: rapport
authors: [Valentin, Tobias, Dagmar, Thor, Alvin, Valdemar]
tags:
  - applied-math
  - filmanbefaling
  - rapport
---

# Projekt 1: Filmanbefaling

> [!info] Aflevering
> Gruppe N (udfyld nummer). Medlemmer: Valentin, Tobias, Dagmar, Thor, Alvin, Valdemar.
> Afleveres som `groupN.pdf` via Learn, senest søndag 29. november 2026, 23:59.
> Maks. 5 A4-sider ekskl. appendiks, mindst 12pt, mindst 2 cm margener. Resultatarket for Exercise 2 ligger i [[#Appendiks A: resultatark for Exercise 2|appendiks A]].

Rapporten bygger på vores notebook `collab_filtering_ex2.ipynb` og teorien i [[Courses/Introduction to applied mathematics/Filmanbefaling/Teori - collaborative filtering|teorinoten]]. Alle tal er efterregnet.

## Introduktion og motivation

### Hvorfor har vi brug for anbefalinger?

Underholdningsindustrien lever af anbefalinger. Netflix, YouTube og Instagram bruger dem til at vise den enkelte bruger det, de sandsynligvis vil se. På et marked med flere titler, end nogen kan overskue, skærer en anbefaling valget ned til de få film, der passer til brugeren. Det samme gælder webshops med tøj, spil eller sko.

### Hvorfor collaborative filtering?

Collaborative filtering (CF) forudsiger en brugers rating ud fra, hvad lignende brugere har gjort. Den har to styrker: den kræver ingen viden om filmenes indhold (kun ratings), og den kan køre automatisk på store datamængder. Derfor er den et naturligt førstevalg, når man har en ratingtabel, men ikke nødvendigvis gode metadata om filmene.

### Processen i collaborative filtering

Tre trin, altid i samme rækkefølge:

> Ratingmatrix **R** ($N \times M$) -> similaritetsmatrix **S** -> prædiktioner **P** for de film, brugeren ikke har set.

1. Start med ratingmatricen **R**: $N$ brugere, $M$ film, indgang $R_{a,i}$ er bruger $a$'s rating af film $i$.
2. Lav **S** ved at måle similariteten mellem hvert par af brugere (eller film).
3. Find de $k$ nærmeste naboer til brugeren, og prædiktér den manglende rating ud fra deres ratings.

Fra prædiktionerne kan vi anbefale de film, der scorer højest for en bruger, som endnu ikke har set dem.

## Metode

Vi byggede et lille CF-system på 6 personer og 6 film, som alle 6 har bedømt. Det gav facit, ratingmatricen **R** (rækker er personer, søjler er film):

| Person | Forrest Gump | Inception | Star Wars V | Interstellar | Lion King | Django |
| --- | --- | --- | --- | --- | --- | --- |
| Valentin | 5 | 4 | 5 | 4 | 3 | 4 |
| Tobias | 3 | 3 | 4 | 4 | 3 | 4 |
| Dagmar | 3 | 4 | 4 | 4 | 5 | 4 |
| Thor | 5 | 3 | 3 | 5 | 3 | 5 |
| Alvin | 5 | 5 | 2 | 5 | 4 | 5 |
| Valdemar | 3 | 4 | 4 | 5 | 5 | 3 |

Fremgangsmåden følger Exercise 2:

1. Hver person skjuler én af sine egne ratings, sin testfilm (Movie X). Vi lægger dem på diagonalen, så person $i$ skjuler film $i$ (Valentin: Forrest Gump, Tobias: Inception, Dagmar: Star Wars V, Thor: Interstellar, Alvin: Lion King, Valdemar: Django).
2. Fordi den skjulte film er forskellig fra person til person, beregner hver person sin egen similaritetsmatrix på sine 5 tilbageværende film. Hver person får derfor sit eget $S_{\text{Euclidean}}$ og $S_{\text{Pearson}}$.
3. Hver person tager sine top 3 naboer og prædikterer Movie X med tre metoder: gennemsnit, vægtet gennemsnit og vægtet gennemsnit korrigeret. Det giver $2 \times 3 = 6$ prædiktioner per person.
4. Vi sammenligner med den sande rating i **R** og måler fejlen med MAE (og MSE).

Formlerne for de to similaritetsmål og de tre prædiktionsmetoder står fuldt ud i [[Courses/Introduction to applied mathematics/Filmanbefaling/Teori - collaborative filtering|teorinoten]]. Kort: euklidisk similaritet $S = 1/(1+D)$ ligger altid i $(0,1]$, mens Pearson ligger i $[-1,1]$ og kan blive negativ. Den korrigerede prædiktion trækker hver nabos eget gennemsnit fra, så den tager højde for, at nogle bedømmer højt og andre lavt.

Resultatarket (de udfyldte Tabel 1 og Tabel 2 per person) ligger i [[#Appendiks A: resultatark for Exercise 2|appendiks A]].

## Analyse og resultater

De seks prædiktioner per person, sammenlignet med den sande rating.

**Euklidisk similaritet**

| Person | Sand | Gennemsnit | Vægtet | Vægtet korrigeret |
| --- | --- | --- | --- | --- |
| Valentin | 5 | 3.667 | 3.550 | 3.758 |
| Tobias | 3 | 4.000 | 4.000 | 3.545 |
| Dagmar | 4 | 4.333 | 4.265 | 4.378 |
| Thor | 5 | 4.333 | 4.333 | 4.133 |
| Alvin | 4 | 3.667 | 3.606 | 3.957 |
| Valdemar | 3 | 4.000 | 4.000 | 4.302 |

**Pearson-similaritet**

| Person | Sand | Gennemsnit | Vægtet | Vægtet korrigeret |
| --- | --- | --- | --- | --- |
| Valentin | 5 | 3.667 | 3.000 | 4.448 |
| Tobias | 3 | 3.667 | 3.567 | 3.072 |
| Dagmar | 4 | 3.667 | **14.477** | **14.477** |
| Thor | 5 | 4.333 | 4.531 | 4.182 |
| Alvin | 4 | 4.333 | **-0.354** | **0.046** |
| Valdemar | 3 | 4.333 | 3.959 | 4.318 |

Gennemsnitlig absolut fejl over alle 6 personer, per kombination:

| Kombination | MAE |
| --- | --- |
| **Euklidisk, vægtet korrigeret** | **0.729** |
| Euklidisk, gennemsnit | 0.778 |
| Pearson, gennemsnit | 0.778 |
| Euklidisk, vægtet | 0.796 |
| Pearson, vægtet korrigeret | 2.865 |
| Pearson, vægtet | 3.138 |

> [!tip] Hvad virker bedst (opgave 6)
> **Euklidisk vægtet korrigeret** er både lavest (MAE 0.729) og mest pålidelig. Euklidisk similaritet ligger altid i $(0,1]$, så nævneren $\sum s$ i vægtningen aldrig kommer tæt på nul, og prædiktionen bliver på skalaen. Korrektionen trækker desuden hver nabos eget niveau fra, hvilket hjælper her, hvor folk bedømmer forskelligt (Alvin og Valentin højt, Tobias og Valdemar lavere), og det er derfor den slår de to simple gennemsnit (0.778), der ellers ligger lige bag. Pearson er teoretisk det skarpere mål, men på kun 3 naboer ophæver de negative similariteter hinanden i $\sum s$, så de vægtede Pearson-prædiktioner skrider (Dagmar 14.5, Alvin -0.35). Med flere naboer eller en stabiliseret vægt ville Pearson forventeligt vinde; som opgaven er sat op, er euklidisk vægtet korrigeret det rigtige valg.

> [!warning] Svaghed vi fandt: Pearson-vægtning er ustabil på et lille datasæt
> For Dagmar giver Pearson vægtet og vægtet korrigeret 14.48, og for Alvin -0.35 og 0.05. Begge ligger uden for skalaen 1 til 5, så det er fejl, ikke dårlige gæt.
>
> Årsagen er, at de 3 nærmeste Pearson-naboer indeholder negative similariteter, der næsten ophæver de positive. De vægtede formler dividerer med $\sum s$, og når den sum er tæt på nul, eksploderer resultatet. Euklidisk similaritet kan ikke ramme dette problem, fordi den altid er positiv.
>
> Fix: divider med $\sum|s|$ i stedet for $\sum s$, drop naboer med negativ similaritet, eller brug flere naboer, så de negative ikke dominerer.

Andre svagheder ved CF, som vores lille forsøg gør tydelige:

- **Lille datasæt.** 6 personer og 6 film er for lidt til at fange nogens egentlige ratingmønster. Med kun 3 naboer kan en enkelt nabo vende en prædiktion.
- **Outliers.** Alvins ene lave rating (2 til Star Wars V, mens resten er 4 og 5) gør hans Pearson-similariteter negative over for folk, han ellers er enig med. Det er derfor hans Pearson-prædiktioner skrider.
- **Cold start og manglende overlap.** En ny bruger eller film uden ratings kan ikke placeres, og to brugere uden fælles film har en udefineret similaritet (sættes til 0).

## Diskussion

### Fordelen ved Pearson frem for euklidisk (teoretisk)

Euklidisk similaritet måler det rå talgab mellem to ratingvektorer. Den ser kun størrelse, ikke retning, og den straffer forskelle i niveau: en streng og en gavmild bedømmer med præcis samme smag ser mindre ens ud, fordi deres tal ligger forskudt. Pearson centrerer hver bruger om sit eget gennemsnit først og måler så, hvor godt de to følges ad på en ret linje. Den fanger derfor fælles mønster uanset niveau, og den kan vise, at to parter er direkte uenige (negativ værdi).

**Illustreret med vores ex2-resultater.** Den bedste stabile kombination brugte euklidisk, men det skyldes datasættets størrelse, ikke at euklidisk er det bedre mål. Pearson fangede reelle sammenhænge (f.eks. ramte Pearson vægtet korrigeret Tobias næsten præcist, 3.07 mod 3), men de negative similariteter i en 3-naboers skare gjorde vægtningen ustabil. Pearsons styrke og dens svaghed har samme rod: den kan blive negativ.

**Illustreret fra film-til-film similaritetsmatricen.** Vi regnede item-item similariteter (søjlerne i **R** som filmvektorer over de 6 brugere).

Euklidisk, film mod film:

| | FG | Inc | SW | Int | LK | Dj |
| --- | --- | --- | --- | --- | --- | --- |
| Forrest Gump | 1.00 | 0.27 | 0.20 | 0.27 | 0.20 | 0.37 |
| Inception | 0.27 | 1.00 | 0.23 | 0.29 | 0.33 | 0.29 |
| Star Wars V | 0.20 | 0.23 | 1.00 | 0.21 | 0.23 | 0.21 |
| Interstellar | 0.27 | 0.29 | 0.21 | 1.00 | 0.26 | 0.33 |
| Lion King | 0.20 | 0.33 | 0.23 | 0.26 | 1.00 | 0.22 |
| Django | 0.37 | 0.29 | 0.21 | 0.33 | 0.22 | 1.00 |

Pearson, film mod film:

| | FG | Inc | SW | Int | LK | Dj |
| --- | --- | --- | --- | --- | --- | --- |
| Forrest Gump | 1.00 | 0.24 | -0.35 | 0.33 | -0.56 | 0.73 |
| Inception | 0.24 | 1.00 | -0.34 | 0.24 | 0.50 | 0.06 |
| Star Wars V | -0.35 | -0.34 | 1.00 | -0.71 | -0.07 | -0.69 |
| Interstellar | 0.33 | 0.24 | -0.71 | 1.00 | 0.19 | 0.24 |
| Lion King | -0.56 | 0.50 | -0.07 | 0.19 | 1.00 | -0.50 |
| Django | 0.73 | 0.06 | -0.69 | 0.24 | -0.50 | 1.00 |

Forskellen springer i øjnene. Alle de euklidiske værdier uden for diagonalen ligger klemt i et smalt bånd fra 0.20 til 0.37, så målet skelner næsten ikke filmene fra hinanden. Pearson spreder sig fra -0.71 til +0.73 og viser også fortegn. To eksempler:

- **Star Wars V og Interstellar:** euklidisk 0.21, altså lige så "forskellige" som næsten alle andre par. Pearson -0.71 afslører, at brugere, der giver den ene en høj rating, typisk giver den anden en lav. Det er en reel modsætning, som euklidisk slet ikke kan udtrykke.
- **Forrest Gump og Django:** Pearson +0.73, den stærkeste positive sammenhæng i tabellen. De to film tiltrækker samme smag. Euklidisk (0.37) er også højest her, men kun med en hårsbredde over resten.

Pearson giver altså et mål, man kan sortere og handle på; euklidisk giver et mål, hvor alt ligner alt lidt.

### Anbefalinger: hvem er de mest og mindst meningsfulde for?

Vi vurderer dette ud fra vores 6x6-resultater, da det er de data, vi tog med fra top 50-undersøgelsen. En anbefaling er meningsfuld, når systemet kan ramme personens egen smag, og det kræver, at personen har ægte, positivt overlap med resten af gruppen.

**Mest meningsfuld: Tobias.** Hans bedste prædiktion ramte 3.07 mod den sande 3 (fejl 0.07), og den kom fra en stabil metode. Han har positive similariteter med flere i gruppen, så naboskaren peger entydigt. Alvin er lige så tæt på via euklidisk (3.96 mod 4), men hans Pearson-tal skred, så hans samlede billede er mere blandet.

**Mindst meningsfuld: Valdemar.** Hans sande rating var 3, men alle metoder prædikterede omkring 4. Hans nærmeste naboer efter ratingmønster gav alle filmen 4 eller 5, så systemet kunne ikke fange hans lavere vurdering, og fejlen på knap 1 var den største i gruppen. Dagmar er et beslægtet tilfælde: hendes Pearson-prædiktion kollapsede (14.5), så det mål kunne slet ikke placere hende pålideligt.

Mønsteret er tydeligt: jo mere en persons ratings deler mønster med gruppen, jo mere pålideligt kan naboskaren forudsige. En outlier (Alvins ene 2-tal, Valdemars afvigende smag) trækker similariteterne skævt og gør anbefalingen mindre meningsfuld.

### Hvorfor er item-based "bedre" end user-based?

I user-based filtering måler **S** similaritet mellem brugere og skal genberegnes, hver gang en ny bruger kommer til, hvilket sker tit. I item-based måler **S** similaritet mellem film, og der kommer langt færre nye film end nye brugere. Derfor skal item-based's similaritetsmatrix opdateres meget sjældnere og er billigere at vedligeholde. Item-based løser altså beregningsprisen og skaleringsproblemet, som er user-based's største svaghed i praksis.

## Konklusion

På vores lille datasæt af 6 personer og 6 film gav **euklidisk vægtet korrigeret** de mest pålidelige prædiktioner (MAE 0.729). Pearson er teoretisk det stærkere mål, fordi det fanger mønster og retning uafhængigt af ratingniveau, og film-til-film matricen viser tydeligt, hvordan Pearson skelner, hvor euklidisk ikke gør. Men netop fordi Pearson kan blive negativ, blev de vægtede Pearson-prædiktioner ustabile på en skare på kun 3 naboer. Med et større datasæt eller en lille stabilisering af vægtene (divider med $\sum|s|$, eller drop negative naboer) ville Pearson forventeligt være det bedste valg. Item-based filtering er at foretrække i praksis, fordi det er billigere at opdatere.

## Appendiks A: resultatark for Exercise 2

De udfyldte Tabel 1 og Tabel 2 per person. Hver celle er nabo, similaritet, naboens rating af personens Movie X.

**Tabel 1: top 3 naboer, euklidisk similaritet**

| Person (Movie X) | Nabo 1 | Nabo 2 | Nabo 3 |
| --- | --- | --- | --- |
| Valentin (Forrest Gump) | Tobias, 0.414, r3 | Dagmar, 0.309, r3 | Thor, 0.274, r5 |
| Tobias (Inception) | Dagmar, 0.333, r4 | Valentin, 0.309, r4 | Valdemar, 0.290, r4 |
| Dagmar (Star Wars V) | Valdemar, 0.414, r4 | Tobias, 0.309, r4 | Valentin, 0.261, r5 |
| Thor (Interstellar) | Valentin, 0.290, r4 | Tobias, 0.290, r4 | Alvin, 0.290, r5 |
| Alvin (Lion King) | Thor, 0.309, r3 | Dagmar, 0.232, r5 | Valentin, 0.224, r3 |
| Valdemar (Django) | Dagmar, 0.500, r4 | Tobias, 0.290, r4 | Valentin, 0.240, r4 |

**Tabel 2: top 3 naboer, Pearson-similaritet**

| Person (Movie X) | Nabo 1 | Nabo 2 | Nabo 3 |
| --- | --- | --- | --- |
| Valentin (Forrest Gump) | Tobias, 0.645, r3 | Thor, 0.000, r5 | Valdemar, -0.423, r3 |
| Tobias (Inception) | Valentin, 0.218, r4 | Thor, 0.167, r3 | Dagmar, 0.000, r4 |
| Dagmar (Star Wars V) | Valdemar, 0.707, r4 | Tobias, 0.000, r4 | Thor, -0.645, r3 |
| Thor (Interstellar) | Alvin, 0.560, r5 | Valentin, 0.327, r4 | Tobias, 0.167, r4 |
| Alvin (Lion King) | Thor, 0.612, r3 | Valdemar, -0.134, r5 | Dagmar, -0.250, r5 |
| Valdemar (Django) | Dagmar, 0.845, r4 | Tobias, 0.327, r4 | Alvin, -0.046, r5 |

## Links

- [[Courses/Introduction to applied mathematics/Filmanbefaling/Teori - collaborative filtering|Teori]]
- [[Courses/Introduction to applied mathematics/Filmanbefaling/Exercise 2 - løsning|Exercise 2, løsning]]
- [[Courses/Introduction to applied mathematics/Filmanbefaling/Exercise 1 - løsning|Exercise 1, løsning]]
- [[Courses/Introduction to applied mathematics/Uger/Uge 12 - Filmanbefaling, del 2|Uge 12]]
