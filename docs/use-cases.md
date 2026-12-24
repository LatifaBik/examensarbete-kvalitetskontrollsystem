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

## UC2 – Ange batchnummer och välja testmetod

**Aktörer**
- Laboratoriepersonal
- Labbchef

**Syfte**
Identifiera vilken batch som ska kvalitetskontrolleras
och välja en lämplig testmetod.

**Förutsättningar**
- Användaren är inloggad.
- Produkten är fördefinierad i systemet.
- Minst en testmetod finns registrerad.

**Huvudflöde**
1. Systemet visar produktinformation.
2. Användaren anger batchnummer.
3. Systemet validerar batchnumret.
4. Systemet visar tillgängliga testmetoder för produkten.
5. Användaren väljer testmetod.
6. Systemet hämtar tillhörande kontrollparametrar
   och specifikationsgränser.
7. Systemet visar ett anpassat inmatningsformulär.

**Alternativt flöde**
- Om batchnummer saknas eller inte uppfyller
  inmatningskraven visas ett felmeddelande.
- Användaren får möjlighet att korrigera batchnumret.

**Resultat**
Batchnummer och testmetod är valda och användaren
kan registrera mätresultat.

**Koppling till krav**
FR2, FR3.

---

## UC3 – Registrera och bedöma mätresultat

**Aktörer**
- Laboratoriepersonal
- Labbchef

**Syfte**
Registrera mätresultat för en batch och automatiskt
bedöma resultatet mot gällande specifikationsgränser.

**Förutsättningar**
- Användaren är inloggad.
- Batchnummer har angetts.
- Testmetod har valts enligt UC2.

**Huvudflöde**
1. Användaren matar in mätresultat för varje kontrollparameter.
2. Systemet validerar inmatade värden.
3. Systemet jämför mätvärden med gällande specifikationsgränser.
4. Systemet bedömer varje kontrollparameter som godkänd
   eller underkänd.
5. Systemet bedömer testets sammanlagda resultat.
6. Systemet visar resultatbedömningen.
7. Användaren bekräftar att testresultatet ska sparas.
8. Systemet hämtar befintlig batch eller skapar en ny batch.
9. Systemet sparar testresultatet med tillhörande mätresultat,
   specifikationsgränser, batch, testmetod, användare och tidpunkt.
10. Systemet bekräftar att testresultatet har sparats.
11. Användaren kan fortsätta testa samma batch utan att
    ange batchnumret på nytt.

**Alternativt flöde:**
- Om obligatoriska mätvärden saknas eller är ogiltiga
  visas ett felmeddelande.
- Användaren får möjlighet att korrigera inmatningen.
- Om användaren avbryter testet sparas inget resultat
  och ingen ny batch skapas.

**Eftervillkor:** Testresultatet och tillhörande mätresultat
är sparade med koppling till produkt, batch, testmetod,
användare och tidpunkt samt är tillgängliga för historik,
spårbarhet och uppföljning.

**Koppling till krav**
FR6, FR7, FR8, FR12, FR14.

---

## UC4 - Visa och filtrera tidigare testresultat

**Aktör:** Laboratoriepersonal och labbchef.

**Syfte:** Söka efter och följa upp tidigare testresultat
för att säkerställa spårbarhet och kvalitetsuppföljning.

**Förutsättningar:** Användaren är inloggad.

**Huvudflöde:**
1. Användaren öppnar sidan för testhistorik.
2. Systemet visar tidigare testresultat med produktkod,
   batchnummer, testmetod, tidpunkt och resultatstatus.
3. Användaren väljer önskat filter: batchnummer,
   testmetod eller resultatbedömning.
4. Systemet visar resultat som matchar valt filter.
5. Användaren väljer ett testresultat för att visa detaljer.
6. Systemet visar mätvärden, enheter, sparade
   specifikationsgränser, resultatbedömning och ansvarig
   användare.

**Alternativt flöde:**
- Om inga testresultat finns visar systemet ett
  informationsmeddelande.
- Om inga resultat matchar valt filter visar systemet
  ett informationsmeddelande.

**Eftervillkor:** Användaren har tillgång till efterfrågade
testresultat och tillhörande information utan att
sparade uppgifter förändras.

**Koppling till krav:** FR9, FR11, FR12.

---

## UC5 - Visa trender

**Aktör:** Laboratoriepersonal och labbchef.

**Syfte:** Följa utvecklingen av produktens kvalitet över
tid och identifiera variationer mellan tillverkningsbatcher.

**Förutsättningar:** Användaren är inloggad.

**Huvudflöde:**
1. Användaren öppnar sidan för trendanalys.
2. Användaren väljer en testmetod.
3. Användaren väljer en tillhörande kontrollparameter.
4. Systemet hämtar historiska mätresultat för vald
   kontrollparameter.
5. Systemet visar mätresultaten i ett linjediagram
   med tidpunkt på X-axeln och mätvärde på Y-axeln.

**Alternativt flöde:**
- Om mätresultat saknas visar systemet ett
  informationsmeddelande.

**Eftervillkor:** Användaren kan följa utvecklingen av
vald kontrollparameter över tid.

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
