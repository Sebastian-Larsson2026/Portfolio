---
layout: portfolio
title: Nätverk
etikett: Kurs 03 / 25 YH-poäng / Avslutad
---

# Nätverk

Under nätverkskursen arbetade jag med hur nätverk är uppbyggda,
hur information transporteras mellan olika system och hur
kommunikationen kan skyddas.

Utöver kursens ordinarie laborationer utvecklar jag min egen
virtuella IT-miljö för att fördjupa mina kunskaper inom
nätverk, infrastruktur och IT-säkerhet.

---

<div class="etikett" style="color: #89dfbf;">
Hemmalabb · Eget initiativ
</div>

## Nordkap 2.0 – Nätverkssäkerhet och krypterad kommunikation

Under nätverkskursen blev jag nyfiken på hur enkelt det
egentligen är att läsa information som skickas över ett
nätverk. Jag valde därför att på fritiden bygga vidare på
[Nordkap](nordkap.html), min tidigare IT-miljö från kursen
Operativsystem – Linux och Windows.

Jag skapade en egen webbsida och skickade information mellan
en Windows-klient och en Linux-server. Med hjälp av Wireshark
kunde jag se hur meddelandet överfördes i klartext. Därefter
implementerade jag HTTPS, konfigurerade brandväggen och
undersökte hur TLS 1.3 skyddar informationen under överföringen.

Genom att jämföra trafiken före och efter förändringen fick
jag praktisk erfarenhet av hur man identifierar risker, inför
säkerhetsåtgärder och verifierar att de fungerar.

**Tekniker och verktyg**

`Wireshark` `TLS 1.3` `OpenSSL` `Apache` `Ubuntu` `UFW`

[Se hur jag genomförde labben och analyserade resultatet →](nordkap-2.html)

---

<div class="etikett" style="color: #a9ddfa;">
Kursslabb - Nätverk
</div>

## GrandLab – två Linuxnät med BGP och brandvägg

Jag byggde två Linuxnät i VMware och kopplade ihop dem med två routrar. Klienterna fick sina IP-adresser automatiskt, och routrarna använde BGP för att utbyta vägar till varandras nät.

För att testa brandväggen anslöt jag med SSH mellan näten och kontrollerade att ett försök på port 8080 blockerades. Efter en omstart av den ena routern kunde klienterna nå varandra igen utan att jag behövde ändra något.

[Se hur jag byggde nätverken och testade brandväggen →](grandlab.html)

---

[← Tillbaka till kursöverblicken](kurser.html)
