# Use Cases – Kvalitetskontrollsystem

## Aktörer

- Laboratoriepersonal: Utför tester, registrerar mätresultat
  och följer upp tidigare resultat.
- Labbchef: Har samma funktioner som laboratoriepersonalen
  samt behörighet att administrera testmetoder,
  kontrollparametrar och specifikationsgränser.

## Översikt över användningsfall

| ID | Användningsfall | Aktör | Krav-ID |
|---|---|---|---|
| UC1 | Logga in | Båda | FR1, FR13 |
| UC2 | Välja testmetod | Båda | FR2, FR3 |
| UC3 | Registrera och bedöma mätresultat | Båda | FR6, FR7, FR8, FR12 |
| UC4 | Visa och filtrera tidigare testresultat | Båda | FR9, FR11 |
| UC5 | Visa trender i mätresultat | Båda | FR10 |
| UC6 | Skapa och uppdatera testmetoder | Labbchef | FR4 |
| UC7 | Hantera kontrollparametrar och specifikationsgränser | Labbchef | FR5 |

## UC1 – Logga in

**Aktör:** Laboratoriepersonal och labbchef.

**Syfte:** Få tillgång till systemet utifrån användarens behörighet.

**Förutsättningar:** Användaren har ett registrerat konto.

**Huvudflöde:**
1. Användaren öppnar systemets inloggningssida.
2. Användaren anger användarnamn och lösenord.
3. Systemet verifierar inloggningsuppgifterna.
4. Systemet identifierar användarens roll.
5. Användaren får tillgång till funktioner utifrån sin behörighet.

**Alternativt flöde:** Vid felaktiga inloggningsuppgifter visas
ett felmeddelande och användaren får försöka igen.

**Eftervillkor:** Användaren är inloggad.

**Koppling till krav:** FR1, FR13.

---

## UC2 – Välja testmetod

**Aktör:** Laboratoriepersonal och labbchef.

**Syfte:** Välja en befintlig testmetod för kvalitetskontroll.

**Förutsättningar:**
- Användaren är inloggad.
- Testmetoder finns registrerade i systemet.

**Huvudflöde:**
1. Användaren öppnar listan över tillgängliga testmetoder.
2. Användaren väljer önskad testmetod.
3. Systemet hämtar metodens kontrollparametrar,
   måttenheter och specifikationsgränser.
4. Systemet visar ett formulär anpassat till vald testmetod.

**Alternativt flöde:** Om inga testmetoder finns tillgängliga
visar systemet ett informationsmeddelande.

**Eftervillkor:** Vald testmetod är tillgänglig för registrering
av mätresultat.

**Koppling till krav:** FR2, FR3.

---

## UC3 – Registrera och bedöma mätresultat

**Aktör:** Laboratoriepersonal och labbchef.

**Syfte:** Registrera mätresultat och automatiskt bedöma
om resultaten uppfyller gällande specifikationsgränser.

**Förutsättningar:**
- Användaren är inloggad.
- En testmetod har valts.
- Kontrollparametrar och specifikationsgränser finns definierade.

**Huvudflöde:**
1. Systemet visar kontrollparametrar och specifikationsgränser
   för vald testmetod.
2. Användaren matar in mätresultat för respektive kontrollparameter.
3. Systemet validerar inmatade värden.
4. Systemet jämför mätresultaten med specifikationsgränserna.
5. Systemet bedömer varje mätresultat som godkänt eller underkänt.
6. Systemet visar en sammanfattande bedömning av testet.
7. Användaren bekräftar och sparar resultatet.
8. Systemet sparar testresultat, bedömning, testmetod,
   specifikationsgränser, ansvarig användare, datum och tid.

**Alternativa flöden:**
- Vid saknade eller ogiltiga mätvärden visas ett felmeddelande
  och användaren får korrigera inmatningen.
- Om en kontrollparameter inte uppfyller specifikationsgränsen
  markeras testet som underkänt.
  Resultatet kan fortfarande sparas.

**Eftervillkor:** Testresultatet är sparat och tillgängligt
för historik, spårbarhet och uppföljning.

**Koppling till krav:** FR6, FR7, FR8, FR12.

---

## UC4 – Visa och filtrera tidigare testresultat

**Aktör:** Laboratoriepersonal och labbchef.

**Syfte:** Söka efter och följa upp tidigare testresultat.

**Förutsättningar:** Användaren är inloggad.

**Huvudflöde:**
1. Användaren öppnar sidan för testhistorik.
2. Systemet hämtar och visar tidigare testresultat.
3. Användaren väljer önskade filter, exempelvis testmetod,
   datumintervall eller resultatbedömning.
4. Systemet visar resultat som matchar valda filter.
5. Användaren väljer ett testresultat för att visa detaljer.

**Alternativt flöde:** Om inga resultat matchar valda filter
visar systemet ett informationsmeddelande.

**Eftervillkor:** Användaren har tillgång till efterfrågade
testresultat och tillhörande information.

**Koppling till krav:** FR9, FR11.

---

## UC5 – Visa trender i mätresultat

**Aktör:** Laboratoriepersonal och labbchef.

**Syfte:** Följa utvecklingen av mätresultat över tid.

**Förutsättningar:**
- Användaren är inloggad.
- Tidigare mätresultat finns registrerade.

**Huvudflöde:**
1. Användaren öppnar sidan för trenduppföljning.
2. Användaren väljer testmetod och kontrollparameter.
3. Användaren väljer önskat datumintervall.
4. Systemet hämtar relevanta mätresultat.
5. Systemet presenterar mätresultaten i ett diagram över tid.

**Alternativt flöde:** Om inga mätresultat finns för vald
parameter och tidsperiod visas ett informationsmeddelande.

**Eftervillkor:** Användaren kan följa och analysera
mätresultatens utveckling över tid.

**Koppling till krav:** FR10.

---

## UC6 – Skapa och uppdatera testmetoder

**Aktör:** Labbchef.

**Syfte:** Skapa och underhålla testmetoder i systemet.

**Förutsättningar:** Användaren är inloggad som labbchef.

**Huvudflöde:**
1. Labbchefen öppnar sidan för administration av testmetoder.
2. Labbchefen väljer att skapa en ny eller uppdatera
   en befintlig testmetod.
3. Labbchefen anger metodnamn, beskrivning och testinstruktioner.
4. Systemet validerar angiven information.
5. Labbchefen sparar testmetoden.
6. Systemet bekräftar att ändringarna har sparats.

**Alternativa flöden:**
- Om obligatoriska uppgifter saknas visas ett felmeddelande.
- Om användaren saknar behörighet nekas åtkomst.

**Eftervillkor:** Testmetoden är sparad i systemet.

**Koppling till krav:** FR4, FR13.

---

## UC7 – Hantera kontrollparametrar och specifikationsgränser

**Aktör:** Labbchef.

**Syfte:** Definiera och underhålla kontrollparametrar
och specifikationsgränser för respektive testmetod.

**Förutsättningar:**
- Användaren är inloggad som labbchef.
- Testmetoden finns registrerad i systemet.

**Huvudflöde:**
1. Labbchefen väljer en befintlig testmetod.
2. Labbchefen lägger till eller uppdaterar kontrollparametrar.
3. Labbchefen anger måttenheter och specifikationsgränser.
4. Systemet validerar angivna värden.
5. Labbchefen sparar ändringarna.
6. Systemet gör de uppdaterade parametrarna och
   specifikationsgränserna tillgängliga för kommande tester.

**Alternativa flöden:**
- Om ogiltiga specifikationsgränser anges visas ett felmeddelande.
- Om användaren saknar behörighet nekas åtkomst.

**Eftervillkor:** Kontrollparametrar och specifikationsgränser
är uppdaterade utan att tidigare sparade testresultat
och deras ursprungliga bedömningar påverkas.

**Koppling till krav:** FR5, FR12, FR13.
