---
layout: portfolio
title: Nordkap Konsult AB
etikett: Operativsystem / Praktiskt kursmoment
---

# Nordkap Konsult AB

I kursen Operativsystem byggde jag en IT-miljö för ett fiktivt företag.
På Windows Server skapade jag användare och grupper i Active Directory.
Från Ubuntu testade jag sedan om två användare med olika roller fick rätt
behörighet till ekonomimappen.

---

## Samma mapp, två olika behörigheter

Jag anslöt till samma delade mapp med `smbclient` och körde `ls` för att
visa innehållet. Mellan testen bytte jag bara användarkonto.

<figure>
  <figcaption>
    <span class="etikett">Test 01</span>
    <strong>Ekonomikonto</strong>
    Listning tillåten
  </figcaption>
  <a href="nordkap-ekonomi.png">
    <img src="nordkap-ekonomi.png" alt="Terminalen visar att ekonomikontot kan lista ekonomimappens innehåll med ls.">
  </a>
</figure>

<figure>
  <figcaption>
    <span class="etikett">Test 02</span>
    <strong>Konsultkonto</strong>
    Listning nekad
  </figcaption>
  <a href="nordkap-konsult.png">
    <img src="nordkap-konsult.png" alt="Terminalen visar NT_STATUS_ACCESS_DENIED när konsultkontot försöker lista samma mapp.">
  </a>
</figure>

## Vad visade testet?

Båda kontona kunde ansluta. Skillnaden syntes först när jag försökte
lista innehållet: ekonomikontot fick en kataloglista, medan konsultkontot
fick `NT_STATUS_ACCESS_DENIED`. Att bara kontrollera att anslutningen
lyckades hade alltså inte räckt.

---

## Nästa del av Nordkap

Här testade jag vem som fick läsa en mapp. I mitt hemmalabb undersökte
jag i stället vem som kunde läsa ett meddelande på väg till webbservern.

[Fortsätt till Nordkap 2.0 – nätverkssäkerhet och krypterad kommunikation →](nordkap-2.html)

[← Till kursen Operativsystem](operativsystem.html)
