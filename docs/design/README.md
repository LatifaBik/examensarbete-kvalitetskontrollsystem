# Användargränssnitt och prototypdesign

## Syfte

Syftet med designarbetet är att visualisera systemets
användargränssnitt, navigering och funktionalitet innan
implementationen påbörjas.

## Low-Fidelity Wireframes – Figma

Lo-Fi Wireframes har tagits fram manuellt i Figma
utifrån systemets funktionella krav, Use Cases
och UML-diagram.

Skisserna fokuserar på struktur, användarflöde,
navigering och funktionalitet.

Länk till Figma: https://www.figma.com/design/wNO31c5Yj8fpmUadM03L05/Kvalitetskontrollsystem-%E2%80%93-Lo-Fi-Wireframes?node-id=0-1&p=f&m=draw

## High-Fidelity Prototype – Lovable

Utifrån de framtagna Lo-Fi Wireframes skapades
en interaktiv High-Fi-prototyp med hjälp av det
AI-baserade designverktyget Lovable.

Prototypen visualiserar systemets grafiska utformning,
navigering och planerade funktionalitet.


Länk till Lovable: https://lovable.dev/projects/76272f8b-8616-45a3-9cca-5e82996598f3?preview-path=%2Ftestmetoder

## Rollbaserad behörighet

Prototypen visualiserar två användarroller:

- Laboratoriepersonal: registrering av testresultat,
  testhistorik och trendanalys.
- Labbchef: samma funktioner samt administration av
  testmetoder, kontrollparametrar och specifikationsgränser.

Behörigheten simuleras i prototypen och implementeras
senare med Spring Security.


## Användning av AI

Lovable användes som stöd för att vidareutveckla
de egenframtagna wireframes till en grafisk prototyp.

Prototypen använder demonstrationsdata och saknar
riktig backend, databasanslutning och autentisering.

Den slutliga applikationen implementeras med Java,
Spring Boot, Thymeleaf, Spring Security och PostgreSQL.
