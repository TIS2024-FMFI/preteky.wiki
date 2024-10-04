# Zapisnice:

## Poznamky zo stretnutia so zadavatelom 30.9.2024

Šk Sandberg je klub bežcov orientačných behov. Majú svoju stránku a SQLite databazu so svojimy bežcami.
Bežci sa prihlasujú na preteky cez stránku is.orienting.sk a musia aj zaplatiť registračný poplatok.
Preto je praktickejšie ak tak robí jeden človek za klub. Vie tak urobiť cez stránku Šk Sandbergu, kde si na daný pretek vyberie bežcov a priradí ich do spravnej kategorie. 
Potom si vie vygenerovať textový súbor ktorý sa dá naimportovať na stranku is.orienting.sk

---

Základným problémom je že veľa pretekov má svoje vlastné kategórie a teda tie by trebalo ručne nahadzovať do databazy Šk Sandberg

---

Softwer by mal zabezpečovať ziskavanie dát pretekov alebo konkrétnych bežcov zo stranky "is.orienting.sk".
Používateľ by si mal v konzole v jednoduchom použivateľskom rozhraní vybrať ktoré dáta chce získať zo stránky.
Pri výbere pretekov by mali byť rôzne možnosti filtrovania, napr 3 najbližšie preteky.
Potom prebehne import pretekov do SQLite databazy na servery klubu ŠK Sandberg. Tam bude môcť použivateľ spraviť prihlásenie súťažiacich za svoj klub.

---
Údaje o pretekoch ktoré nás primárne zaujímajú sú:
  - datum
  - nazov
  - deadline prihlasovania 
  - kategorie
  - miesto

Do SQLite dávame primárne:
  - dátum preteku
  - názov preteku 
  - deadline na prihlasovanie
  - kategórie

pri kategóriach je veľmi podstatné aby sme dodržali presný formát stringu

Do exportného súbor ktorý si používateľ generuje dávame:
- registracne cislo bežca
- kategoria bežca
- meno bežca

Pri výpise pretekov vypisujeme:
- datum
- miesto
- kategorie
  
---

Stránka is.orienting.sk má API cez ktoré vieme s ňou komunikovať. 
Budeme tu mať testovací klub "kruzky orientacneho behu"
Je úplne v poriadku ak náš software bude bežať lokálne na počítači 

---
Ďaľšie možné rožšírenia softweru možu byť veci ako automatizované prihlásenie bežcov na stránku "is.orienting.sk", získanie štatistík o danom bežcovi alebo import pretekov do Google kalendára

---

Zadávateľ povedal že by bol rád keby to bolo spravené v C++ alebo v Jave, je však ochotný dohodnúť sa na alternatíve, pre nás python

----------

Raz za dva týždne by sme sa mali zadavateľovi hlásiť s progressom

----------
[praca minulorocnej skupiny](https://github.com/TIS2023-FMFI/sportovy-pretek)


