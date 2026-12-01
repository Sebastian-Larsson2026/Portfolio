---
layout: portfolio
title: "RANSOM – från lösenbrev till gärningsperson"
---

[← Till kursöverblicken](kurser.html)

Python · 20 YH-poäng · Avslutad kurs

# Vem stal datorn?

Det började med ett krypterat lösenbrev. I kursprojektet RANSOM använde jag Python för att utreda ett fiktivt datorintrång och en stulen dator. Uppgiften var att ta reda på vad angriparen krävde, vilken dator som saknades och vem som hade tagit den.

## 01 / Vad stod det i lösenbrevet?

Jag skrev en funktion som speglade bokstäver och siffror med Atbash-chiffret. När jag avkodade brevet kunde jag läsa kravet: 75 bitcoin före måndag kl. 09.00, annars skulle företagets kunduppgifter säljas.

## 02 / Vilka lämnade datorhallen?

Jag filtrerade passageloggen efter utpasseringar den 14 augusti kl. 13.00–18.59. En person hade gått ut två gånger. När jag räknade varje ID bara en gång återstod fyra misstänkta.

## 03 / Vilken dator var stulen?

Jag jämförde GPS-positionerna för 19 datorer. Arton hade minst en annan dator i närheten. Den nittonde, `makar`, var ensam och hade sin registrerade position i Uppsala.

## 04 / Vem av de fyra hade tillgång till rätt rum?

I `rooms.csv` hittade jag kopplingen mellan `makar` och `room-3-2`. Sedan lät jag programmet jämföra de fyra misstänktas behörigheter med just det rummet. Resultatet sparades i `rapport.csv`:

| Misstänkt | ID | Behörighet till room-3-2 |
|---|---|---|
| Robert Bennett | id001 | Ja |
| Lars Jonsson | id009 | Nej |
| Karen Mclean | id007 | Nej |
| Britt Andersson | id015 | Nej |

**Fallet löst: Robert Bennett (`id001`).** Han var den enda som både hade lämnat datorhallen under den aktuella tiden och hade behörighet till rummet där `makar` hörde hemma.

Jag testade också vad programmet gjorde om ingen eller flera personer matchade. Då skulle det säga att det inte gick att peka ut en enda person, i stället för att gissa.
