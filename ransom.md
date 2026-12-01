---
layout: portfolio
title: "RANSOM – en datorstöld utredd med Python"
---

[← Till kursöverblicken](kurser.html)

Python · 20 YH-poäng · Kursprojekt RANSOM

# Vem hade tillgång till rummet?

En dator hade försvunnit i en fiktiv stöldutredning. Min uppgift var att använda Python för att besvara två frågor: Vilket rum hörde datorn till, och vilka användare hade tillgång dit?

## Så följde jag spåren

1. **Hitta rummet.** Jag jämförde GPS-positioner och använde rumsdata från en CSV-fil för att koppla datorn till ett rum.
2. **Läsa passageloggen.** Jag använde Python för att filtrera loggen och plocka ut de passager som var relevanta för utredningen.
3. **Kontrollera behörigheten.** Jag jämförde passagerna med användarnas behörigheter för att se vilka som hade tillgång till rummet.

## Vad lärde jag mig?

En behörighet och en passage svarar på olika frågor. Behörigheten visar vem som fick gå in. Loggen visar vilken passage som registrerades. Ingen av dem visar på egen hand vem som tog datorn.
