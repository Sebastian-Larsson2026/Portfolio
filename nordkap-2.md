---
layout: portfolio
title: Nordkap 2.0 – Nätverkssäkerhet och krypterad kommunikation
etikett: Nätverk / Hemmalabb / Eget initiativ
---

[← Nätverk](natverk.html) · [Första delen av Nordkap](nordkap.html)

# Nordkap 2.0 – Nätverkssäkerhet och krypterad kommunikation

Under nätverkskursen blev jag nyfiken på hur enkelt det egentligen är att läsa
information som skickas över ett nätverk. Jag valde därför att på fritiden
bygga vidare på Nordkap, min tidigare IT-miljö från kursen Operativsystem – Linux och Windows.

Jag skapade en egen webbsida och skickade samma testmeddelande från Windows 11
till min Ubuntu-server, först över HTTP och sedan över HTTPS.
**Med HTTP kunde jag läsa hela meddelandet i Wireshark. Med HTTPS såg jag
fortfarande vilka datorer som kommunicerade, men inte meddelandet.**

## Så skyddade jag trafiken

Jag begränsade åtkomsten till webbservern med brandväggen UFW.
Den styr vilka klienter som får ansluta, men krypterar inte det de skickar.
För att skydda innehållet på vägen aktiverade jag HTTPS i Apache och
skapade ett självsignerat certifikat med OpenSSL.

Webbläsaren litade inte automatiskt på certifikatet. Jag jämförde därför
dess SHA-256-fingeravtryck i Edge med det jag tog fram direkt på servern.
De matchade.

## Före och efter i Wireshark

Jag fångade trafiken i VMware. Klicka på en bild för att se den i full storlek.

<figure>
  <figcaption>
    <span class="etikett">HTTP / Port 80</span>
    <strong>Läsbar text</strong>
    I GET-anropet kunde jag läsa <code>NORDKAP-HEMLIGT-2026</code>.
  </figcaption>
  <a href="nordkap-http.webp"><img src="nordkap-http.webp" alt="Wireshark visar testmeddelandet i webbadressen efter meddelande= i GET-anropet."></a>
</figure>

<figure>
  <figcaption>
    <span class="etikett">HTTPS / Port 443</span>
    <strong>Krypterad trafik</strong>
    Wireshark visar TLS 1.3, IP-adresser och paketstorlekar.
  </figcaption>
  <a href="nordkap-tls.webp"><img src="nordkap-tls.webp" alt="TLS 1.3 Server Hello och Application Data mellan Windows och Ubuntu."></a>
</figure>

<figure>
  <figcaption>
    <span class="etikett">Kontroll / Port 443</span>
    <strong>Ingen träff</strong>
    Inget enskilt paket i sökningen innehöll hela testmeddelandet i klartext.
  </figcaption>
  <a href="nordkap-sokning.webp"><img src="nordkap-sokning.webp" alt="Wireshark visar en tom lista efter sökning på testmeddelandet på TCP-port 443."></a>
</figure>

## Vad jag tar med mig

HTTPS skyddade meddelandet under överföringen. Men mitt formulär använde
GET, så texten syntes fortfarande i webbläsarens adressfält och kunde hamna
i serverns loggar. I en tjänst för känsliga uppgifter skulle jag därför
också hålla meddelandet utanför webbadressen och se över vad som loggas.

---

[← Första delen av Nordkap](nordkap.html) · [Till nätverkskursen →](natverk.html)
