---
publish: true
title: Speedrun Map (Programming)
course: Programming
type: speedrun-map
tags:
  - programming
  - python
  - speedrun
  - studieplan
---

# Speedrun Map: Programming (Python)

Emnerne står i den rækkefølge, der er bedst at lære dem i. Se [[Programming|kursusforsiden]] og [[Courses/Programming/Cheat Sheet|Cheat Sheet]]. Emnerne følger de 12 emnenoter, og sproget er Python.

Se også [[Flashcards/Programming Flashcards|flashcards]] og [[Self-Tests/Programming Test|selvtesten]].

★ = video fra kanalen [Computer Engineering Jitty](https://www.youtube.com/@compengineerjitty) (Python Part 1 til 19). Til filhåndtering, fejlhåndtering og klasser bruges Corey Schafer og CS50P; officielle Python-docs bruges som opslag.

## Oversigt

| # | Emne |
| --- | ------ |
| 1 | Grundlæggende: variabler, typer, input/output, operatorer |
| 2 | Kontrolflow: betingelser og løkker |
| 3 | Funktioner |
| 4 | Samlinger og strings |
| 5 | Fejlhåndtering |
| 6 | Filhåndtering |
| 7 | Klasser og OOP |
| 8 | Eksamensteknik: læse, spore og skrive kode |

## 1. Grundlæggende

### 1.1 Variabler og datatyper (ca. 1,5 t)
- **Variabel:** et navn på en værdi; tildeling med `=`. Se [[Courses/Programming/01 Variabler og datatyper|Variabler og datatyper]].
- **Typer:** `int`, `float`, `str`, `bool`; `type()` viser typen. Se [[Reference/Programmering/Alle datatyper|Alle datatyper]].
- **Casting:** `int()`, `float()`, `str()`, `bool()`.
- **Flydende komma:** `0.1 + 0.2` er ikke præcis `0.3`.
- **Typisk opgave:** hvad udskriver programmet, og hvilken type har udtrykket?

**Ressourcer:** [★ Jitty: Introduction to Python, The 4 Data Types](https://www.youtube.com/watch?v=jqKB9H_5eN0) · [★ Jitty: Python Part 2, Introduction to Variables](https://www.youtube.com/watch?v=ggwRwy-u7tI) · [★ Jitty: Python Part 1, Printing, Commenting, and String Concatenation](https://www.youtube.com/watch?v=xEddYwojqAc) · [CS50P: Lecture 0, Functions, Variables](https://www.youtube.com/watch?v=JP7ITIXGpHk) · [Python docs: An Informal Introduction](https://docs.python.org/3/tutorial/introduction.html) · [Python docs: Floating-Point Arithmetic](https://docs.python.org/3/tutorial/floatingpoint.html)

### 1.2 Input og output (ca. 1 t)
- **`input()`** giver altid en `str`; cast før du regner. Se [[Courses/Programming/02 Input og output|Input og output]].
- **`print()`** med `sep` og `end`; **f-strings** til formatering.
- **Typisk opgave:** læs to tal, udskriv resultatet pænt formateret.

**Ressourcer:** [★ Jitty: Python Part 4, Built-In Functions: User Input, Type Casting](https://www.youtube.com/watch?v=EcjNGidGJ9c) · [Corey Schafer: F-Strings, advanced string formatting](https://www.youtube.com/watch?v=nghuHvKLhJA) · [Python docs: Input and Output](https://docs.python.org/3/tutorial/inputoutput.html)

### 1.3 Operatorer (ca. 1,5 t)
- **Aritmetik:** `+ - * / // % **`; `/` giver altid `float`, `//` heltalsdivision, `%` rest. Se [[Courses/Programming/03 Operatorer|Operatorer]] og [[Reference/Programmering/Alle operatorer|Alle operatorer]].
- **Sammenligning og logik:** `== != < > <= >=`, `and or not`, `in`.
- **Præcedens:** `**` før `*` før `+`; brug parenteser.
- **Typisk opgave:** er et tal lige (`% 2`), ciffersum med `//` og `%`.

**Ressourcer:** [★ Jitty: Python Part 7, If Statements, Conditionals, and Logical Operators](https://www.youtube.com/watch?v=EZ5DjcLuktQ) · [★ Jitty: Python Part 5, Libraries and Modules (Math, Time, Random)](https://www.youtube.com/watch?v=fS0h8l6ZEP4) · [CS50P: Lecture 0](https://www.youtube.com/watch?v=JP7ITIXGpHk)

### Mastery checklist: grundlæggende

---

## 2. Kontrolflow: betingelser og løkker

### 2.1 Betingelser (ca. 2 t)
- **`if` / `elif` / `else`** med kolon og indrykning. Se [[Courses/Programming/04 Betingelser|Betingelser]] og [[Reference/Programmering/Kontrolstrukturer|Kontrolstrukturer]].
- **Sammensatte betingelser** med `and`/`or`/`not`; **sandhedsværdier** (tom streng og 0 er falsk).
- **Typisk opgave:** klassificér et tal eller en karakter; skriv en betingelseskæde uden overlap.

**Ressourcer:** [★ Jitty: Python Part 7, If Statements, Conditionals, and Logical Operators](https://www.youtube.com/watch?v=EZ5DjcLuktQ) · [Corey Schafer: Conditionals and Booleans](https://www.youtube.com/watch?v=DZwmZ8Usvnk) · [CS50P: Lecture 1, Conditionals](https://www.youtube.com/watch?v=_b6NgY_pMdw)

### 2.2 `for`-løkker (ca. 2 t)
- **`for x in ...`** og **`range(start, stop, step)`** (stopper før `stop`). Se [[Courses/Programming/05 Løkker|Løkker]].
- **`enumerate`** giver index og element.
- **Nestede løkker** til mønstre og tabeller.

**Ressourcer:** [★ Jitty: Python Part 9, Introduction to For Loops, Range and Enumerate](https://www.youtube.com/watch?v=n1WxFHaUlIE) · [★ Jitty: Python Part 12, Nested For Loops, Staircase Print Problem](https://www.youtube.com/watch?v=KFEWt7x0mrs) · [Corey Schafer: Loops and Iterations](https://www.youtube.com/watch?v=6iF8Xb7Z3wQ)

### 2.3 `while`, `break`, `continue` (ca. 2 t)
- **`while`** kører så længe betingelsen er sand; ændr noget i løkken, ellers løber den evigt.
- **`break` / `continue` / `pass`.**
- **Typisk opgave:** bliv ved at spørge til input er gyldigt; akkumulér en sum til en grænse.

**Ressourcer:** [★ Jitty: Python Part 8, While Loops and Loop Controllers](https://www.youtube.com/watch?v=jSDaK1W6tbY) · [Corey Schafer: Else Clauses on Loops](https://www.youtube.com/watch?v=Dh-0lAyc3Bc)

### Mastery checklist: kontrolflow

---

## 3. Funktioner

### 3.1 Definition, parametre og `return` (ca. 2 t)
- **`def`** og kald; `return` sender værdi ud og stopper funktionen (uden `return` får du `None`).
- **Scope:** variabler inde i funktionen er lokale; se [[Glossary]].
- **Typisk opgave:** skriv `max_of_three`, `is_prime`, `count_vowels`.

**Ressourcer:** [★ Jitty: Python Part 3, Functions, Scope, Arguments and Return](https://www.youtube.com/watch?v=5ZZYq31DgYU) · [Corey Schafer: Functions](https://www.youtube.com/watch?v=9Os0o3wzS_I)

### 3.2 Standardargumenter og `*args`/`**kwargs` (ca. 1,5 t)
- **Standardværdier:** `def f(x, n=2)`; ændringsbare standardværdier er en fælde.
- **Nøgleordsargumenter,** `*args` og `**kwargs`.

**Ressourcer:** [★ Jitty: Python Part 16, Keyword Arguments and Default Parameters](https://www.youtube.com/watch?v=PjZP4ySCH1s) · [★ Jitty: Python Part 17, *Args and **Kwargs](https://www.youtube.com/watch?v=Ztafbz-dDWM)

### 3.3 Rekursion (ca. 1,5 t)
- **Basistilfælde + rekursivt kald** der nærmer sig basistilfældet.
- **Eksempler:** fakultet, Fibonacci.
- **Typisk opgave:** spor et rekursivt kald; omskriv en løkke til rekursion.

**Ressourcer:** [★ Jitty: Python Part 18, Recursion, Fibonacci Sequence and Factorial](https://www.youtube.com/watch?v=XEhNGKCbnFg) · [CS50P: Lecture 0](https://www.youtube.com/watch?v=JP7ITIXGpHk)

### Mastery checklist: funktioner

---

## 4. Samlinger og strings

### 4.1 Lister (ca. 2,5 t)
- **Index og slicing:** `l[0]`, `l[-1]`, `l[1:4]` (stopper før 4). Se [[Courses/Programming/07 Lister|Lister]].
- **Metoder:** `append`, `pop`, `insert`, `sort`, `reverse`; lister kan ændres.
- **2D-lister** og indeksering `m[i][j]`.
- **Comprehensions:** `[x*x for x in l if x > 0]`.
- **Typisk opgave:** find maksimum/gennemsnit uden indbyggede funktioner; filtrér en liste.

**Ressourcer:** [★ Jitty: Python Part 6, Introduction to Lists](https://www.youtube.com/watch?v=fRCT_A78hNM) · [★ Jitty: Python Part 13, 2D Lists and Indexing](https://www.youtube.com/watch?v=lEHolV2ZhPg) · [★ Jitty: Python Part 19, List and Dictionary Comprehension](https://www.youtube.com/watch?v=wFGK17SEtIM) · [Corey Schafer: Slicing Lists and Strings](https://www.youtube.com/watch?v=ajrtAuDg3yw) · [Python docs: Data Structures](https://docs.python.org/3/tutorial/datastructures.html)

### 4.2 Dictionaries, tuples og sets (ca. 2,5 t)
- **Dictionary:** nøgle til værdi; `get()` crasher ikke; `keys/values/items`. Se [[Courses/Programming/08 Dictionaries tuples og sets|Dictionaries, tuples og sets]].
- **Tuple:** kan ikke ændres; pakkes ud med `a, b = t`.
- **Set:** ingen dubletter, ingen rækkefølge; union, fællesmængde.
- **Typisk opgave:** tæl ordfrekvenser med en dictionary; fjern dubletter med et set.

**Ressourcer:** [★ Jitty: Python Part 14, Dictionaries and Dictionary Methods](https://www.youtube.com/watch?v=7X4imbBOtVc) · [★ Jitty: Python Part 15, Introduction to Tuples and Sets](https://www.youtube.com/watch?v=T-h2qzlofKs) · [Corey Schafer: Dictionaries](https://www.youtube.com/watch?v=daefaLgNkw0) · [Corey Schafer: Lists, Tuples, and Sets](https://www.youtube.com/watch?v=W8KRzm-HUcc)

### 4.3 Strings (ca. 3 t)
- **Index/slicing** som lister, men strings kan ikke ændres. Se [[Courses/Programming/09 Strings|Strings]].
- **Metoder:** `split`, `join`, `strip`, `replace`, `find`, `upper/lower`. Se [[Reference/Programmering/String metoder|String metoder]].
- **Formatering:** f-strings og `format`.
- **Typisk opgave:** tæl vokaler, tjek palindrom, vend ord.

**Ressourcer:** [★ Jitty: Python Part 10, String Indexing](https://www.youtube.com/watch?v=9G7RGtEfYG8) · [★ Jitty: Python Part 11, String Methods and Formatting](https://www.youtube.com/watch?v=y6vKbClUOgo) · [Corey Schafer: Strings, Working with Textual Data](https://www.youtube.com/watch?v=k9TUPpGqYTo) · [Python docs: String methods](https://docs.python.org/3/library/stdtypes.html)

### Mastery checklist: samlinger og strings

---

## 5. Fejlhåndtering

### 5.1 `try`/`except` (ca. 3 t)
- **Struktur:** `try`, `except Type`, `else` (kun hvis intet gik galt), `finally` (kører altid). Se [[Courses/Programming/12 Fejlhåndtering|Fejlhåndtering]].
- **Typiske fejl:** `ValueError`, `TypeError`, `KeyError`, `IndexError`, `ZeroDivisionError`, `FileNotFoundError`. Se [[Reference/Programmering/Fejltyper|Fejltyper]].
- **Undgå bar `except:`;** den skjuler dine egne fejl.
- **`raise`** til egne fejl.
- **Typisk opgave:** bliv ved at spørge til brugeren giver et gyldigt tal.

**Ressourcer:** [Corey Schafer: Using Try/Except Blocks for Error Handling](https://www.youtube.com/watch?v=NIWwJbo-9_8) · [CS50P: Lecture 3, Exceptions](https://www.youtube.com/watch?v=LW7g1169v7w) · [Python docs: Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html) · [Python docs: Built-in Exceptions](https://docs.python.org/3/library/exceptions.html) · ★ Jitty: ingen video om fejlhåndtering fundet.

### Mastery checklist: fejlhåndtering

---

## 6. Filhåndtering

### 6.1 Læse og skrive filer (ca. 3 t)
- **`with open(navn, "r"|"w"|"a") as f:`** lukker filen automatisk. Se [[Courses/Programming/10 Filhåndtering|Filhåndtering]].
- **Læs:** `f.read()`, `f.readline()`, `for linje in f`; `strip()` fjerner linjeskift.
- **Skriv:** `f.write()` (husk `\n`); `"w"` overskriver, `"a"` tilføjer.
- **CSV** som alternativ.
- **Typisk opgave:** læs tal fra en fil og skriv summen til en anden; tæl linjer/ord.

**Ressourcer:** [Corey Schafer: File Objects, Reading and Writing to Files](https://www.youtube.com/watch?v=Uh2ebFW8OYM) · [CS50P: Lecture 6, File I/O](https://www.youtube.com/watch?v=KD-Yoel6EVQ) · [Corey Schafer: CSV Module](https://www.youtube.com/watch?v=q5uM4VKywbA) · [Python docs: Reading and Writing Files](https://docs.python.org/3/tutorial/inputoutput.html) · ★ Jitty: ingen video om filer fundet.

### Mastery checklist: filhåndtering

---

## 7. Klasser og OOP

### 7.1 Klasser, objekter og `__init__` (ca. 2 t)
- **Klasse og objekt:** tegning og konkret forekomst. Se [[Courses/Programming/11 Klasser og OOP|Klasser og OOP]].
- **`__init__` og `self`:** konstruktør og reference til objektet selv.
- **Attributter og metoder;** klassevariabler vs. instansvariabler.
- **Typisk opgave:** skriv klassen `BankKonto` med `indsæt` og `hæv`.

**Ressourcer:** [Corey Schafer: Python OOP Tutorial 1, Classes and Instances](https://www.youtube.com/watch?v=ZDa-Z5JzLYM) · [Corey Schafer: OOP Tutorial 2, Class Variables](https://www.youtube.com/watch?v=BJ-VvGyQxho) · [CS50P: Lecture 8, Object-Oriented Programming](https://www.youtube.com/watch?v=e4fwY9ZsxPw) · [Python docs: Classes](https://docs.python.org/3/tutorial/classes.html) · ★ Jitty: ingen OOP-video fundet.

### 7.2 Specielle metoder og nedarvning (ca. 2 t)
- **`__str__` / `__repr__`** og andre dunder-metoder.
- **Nedarvning:** underklasse, `super().__init__()`, overskrive metoder.
- **Typisk opgave:** `Hund` og `Kat` der arver fra `Dyr`.

**Ressourcer:** [Corey Schafer: OOP Tutorial 5, Special (Magic/Dunder) Methods](https://www.youtube.com/watch?v=3ohzBxoFHAY) · [Corey Schafer: OOP Tutorial 4, Inheritance](https://www.youtube.com/watch?v=RSl87lqOXDE)

### 7.3 Properties (ca. 2 t)
- **`@property`** getter og setter til kontrolleret adgang.
- **Indkapsling:** valider i setter.

**Ressourcer:** [Corey Schafer: OOP Tutorial 6, Property Decorators](https://www.youtube.com/watch?v=jCzT9XFZ5bw)

### Mastery checklist: OOP

---

## 8. Eksamensteknik: læse, spore og skrive kode

### 8.1 Sporing og fejlfinding (ca. 2 t)
- **Variabeltabel:** skriv værdierne for hver iteration.
- **Typiske fejl:** off-by-one i `range`, `=` vs `==`, glemt `return`, ændring af liste mens du løber over den.
- **Typisk opgave:** "hvad udskriver programmet?" og "find fejlen".

**Ressourcer:** [CS50P: Lecture 3, Exceptions](https://www.youtube.com/watch?v=LW7g1169v7w) til fejlsøgning; ellers [[Courses/Programming/Cheat Sheet|Cheat Sheet]]. Ingen bedre enkeltvideo fundet.

### 8.2 Skriv funktioner på tid (ca. 2 t)
- **Metode:** 1) forstå input/output, 2) skriv et testkald, 3) skriv den simpleste løsning, 4) test grænsetilfælde (tom liste, 0, negativ).
- **Typisk opgave:** 20 minutter pr. delopgave.

**Ressourcer:** [CS50P: Full Course, freeCodeCamp](https://www.youtube.com/watch?v=nLRL_NcnK-4) (opslag, ikke hele).

### Mastery checklist: eksamensteknik

---

## Links

- [[Programming|Kursusforside]]
- [[Courses/Programming/Cheat Sheet|Cheat Sheet]]
- [[Courses/Programming/Begreber|Begreber]]
- [[Flashcards/Programming Flashcards|Flashcards]]
- [[Self-Tests/Programming Test|Selvtest]]
- [[Study-Roadmap]]
