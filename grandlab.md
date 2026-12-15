---
layout: portfolio
title: GrandLab
etikett: Kursslabb - Nätverk
---

# GrandLab – två Linuxnät med BGP och brandvägg

*Kursslabb - Nätverk*

Jag byggde två nät i VMware med en Ubuntu-klient och en router i varje nät. Klienterna fick IP-adress och gateway via DHCP och nådde internet via NAT. På routrarna använde jag FRRouting för att sätta upp BGP. Det gjorde att varje router kunde berätta för den andra vilket nät den hade direkt anslutning till.

Med nftables ställde jag in vilken trafik som fick passera mellan näten: ping och SSH var tillåtna, resten blockerades.

### Tillåten trafik

Jag anslöt från VM1 till VM3 via SSH. Kommandot `hostname` gav svaret `sebbevm3` och bekräftade att jag var på rätt maskin.

![Tillåten trafik i GrandLab](grandlab-bilder/ssh.png)

### Blockerad trafik

Från samma klient försökte jag sedan nå VM3 på port 8080. Anslutningen fick inget svar, och på routern såg jag att räknaren för blockerade paket hade ökat från noll till tre.

![Blockerad trafik i GrandLab](grandlab-bilder/trafiktest.png)

### Efter omstart

Jag startade om routern VM2 för att kontrollera att inställningarna höll. Brandväggsreglerna laddades automatiskt och BGP-anslutningen till VM4 kom tillbaka. När jag pingade från VM1 till VM3 fick jag svar på alla fyra paketen.

![Efter omstart i GrandLab](grandlab-bilder/bgp.png)
