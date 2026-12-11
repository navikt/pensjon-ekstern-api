---
title: Innhenting av alderspensjon for de født før 1963 (V3)
permalink: /funksjonelle-omrader/simuleringer/samhandlere/alderspensjon-v3/
---

[Simuleringer](../../) / [Samhandlere](../)

# Innhenting av alderspensjon for de født før 1963 (V3)

Offentlige tjenestepensjonsordninger kan innhente en AP-prognose fra Nav for personer født før 1963. Privat AFP kan inngå gjennom `simulerMedAfpPrivat`, og API-et kan håndtere endring av løpende AP-uttak.

[Åpne AP V3 i Swagger][swagger-v3].

## Prosess

1. Oppgi første uttaksfase, eventuell senere heltuttaksfase, inntekter og familie- og utenlandsforutsetninger.
2. Angi om privat AFP skal inngå. Det er en beregningsforutsetning, ikke dokumentasjon på AFP-rett.
3. Nav beregner ut fra oppgitt scenario og registergrunnlaget. Eksisterende vedtak kan påvirke om det beregnes en endring.
4. Kontroller resultat og avslag før beløpene brukes i veiledning.

Ønsker du tidsbegrenset offentlig AFP før AP, bruk i stedet [prosessen for AFP etterfulgt av AP](../afp-etterfulgt-av-ap/). Dette er alternative produkter.

## Regler og avgrensninger

- V3 kontrollerer uttaksdatoer mot årskullets nedre og øvre grense. Ved gradert uttak gjelder øvre grense også senere helt uttak. Datoene skal være første dag i måneden og strengt etter dagens dato.
- Ved gradert uttak kreves en senere heltuttaksfase. Første grad på 100 % utelukker et ekstra heltuttaksobjekt i inngangsvalidatoren.
- Ukjent uttaksgrad kan mappes til 100 %. Det er ikke en støttet kontraktsverdi eller en garanti for at resten av forespørselen godtas.
- EPS-input og sivilstand inngår i grunnlaget. Ikke overfør standardverdier fra V4 eller Norsk Pensjon V2.

Se [V3-validatoren][kilde-v3-validator] og [mapperen][kilde-v3-map]. Felles vilkår om opptjening og trygdetid gjelder, men responsprofilen er forskjellig fra V4.

## AFP Privat
Dersom `simulerMedAfpPrivat` settes til `true` som input, vil en simulert AFP-Privat-beholdning beregnes og returneres. Dette ble innført som en del av tjenesten for å gjøre tjenestepensjonsordningene i stand til å beregne AFP offentlig livsvarig før API-et for å innhente simulert beholdningsgrunnlag for AFP offentlig livsvarig var tilgjengelig. Merk at å bruke denne opsjonen for å beregne AFP offentlig livsvarig kan føre til at tidligst mulig uttak kan feilaktig bli på et tidligere tidspunkt, da beløp for AFP Privat generelt er høyere en beløpet for AFP livsvarig offentlig.

Det har ikke vært uttrykt et behov fra tjenestepensjonsordningene å kunne få simulert AFP Privat i seg selv, så [V4 (for de født fra og med 1963)](../alderspensjon-v4/) har ikke denne opsjonen.

## Trygdetid
(TODO: få inn en beskrivelse av håndtering av antall år i utlandet dersom forrige AP-vedtak ble gjort med 0 år utland)

## Tolk resultatet

Utilstrekkelig opptjening eller trygdetid kan gi HTTP 400. V3 bruker ikke V4s `simuleringSuksess`-profil.

En vellykket AP-prognose bekrefter ikke samtidig rett til uføretrygd eller andre ytelser. Les [forbeholdet om samlet AP- og uføregrad](../#uforetrygd) og [felles beregningsforutsetninger](../#felles-forbehold).

[swagger-v3]: {{ '/api/alderspensjon/simulering2025/simulering2025.html' | relative_url }}#/Alderspensjon%20V3/simulerAlderspensjonV3
[kilde-v3-validator]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/alderspensjon/api/samhandler/acl/v3/AlderspensjonSpecValidatorV3.kt#L24-L90
[kilde-v3-map]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/alderspensjon/api/samhandler/acl/v3/AlderspensjonSpecMapperV3.kt#L19-L78
