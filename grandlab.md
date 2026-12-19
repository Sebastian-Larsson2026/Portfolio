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

Jag testade brandväggen från båda klientnäten. Ping fungerade åt båda hållen, medan anslutningsförsök till TCP-port 8080 stoppades. På respektive router kunde jag se hur räknaren för blockerade paket ökade under testet.

![VM4:s brandvägg visar åtta tillåtna ICMP-paket och tre blockerade paket](grandlab-bilder/vm4-brandvagg.webp)

### Efter omstart

Jag startade om en router i taget. I båda fallen återupprättades BGP-anslutningen automatiskt och klienterna kunde nå varandra igen. Efter omstarten av VM4 kontrollerade jag också att VM3 fortfarande kunde nå internet och slå upp domännamn.

![VM4 efter omstart: brandväggstabellerna är laddade och BGP visar ett mottaget och ett annonserat nät](grandlab-bilder/vm4-efter-omstart.webp)
