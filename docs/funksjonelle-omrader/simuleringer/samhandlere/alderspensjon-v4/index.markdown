---
title: Innhenting av alderspensjon for de født fra og med 1963 (V4)
permalink: /funksjonelle-omrader/simuleringer/samhandlere/alderspensjon-v4/
---

[Simuleringer](../../) / [Samhandlere](../)

# Innhenting av alderspensjon for de født fra og med 1963 (V4)

Offentlige tjenestepensjonsordninger kan innhente en AP-prognose fra Nav for personer født i 1963 eller senere. Rettighetsdato for livsvarig offentlig AFP kan inngå i beregningsforutsetningene.

[Åpne AP V4 i Swagger][swagger-v4].

## Prosess

1. Oppgi helt uttak, eventuell gradert fase, framtidig inntekt, utenlandsår og EPS-forutsetninger.
2. Oppgi eventuell dato for rett til livsvarig offentlig AFP. API-et har ikke en privat-AFP-inngang.
3. Bruk eventuelt [TMU V1](../../grunnlag-offentlig-tjenestepensjon/#tmu-forbehold) som underlag for valg av AP-start. TMU er ikke en beløpsprognose eller et ubetinget positivt vilkårsutfall.
4. Kall V4 og les funksjonelt resultat, årsaker og eventuelt forslag til alternativt uttak.

## Regler og forskjeller fra V3

V4 flytter andre uttaksdager til neste måneds første, mens V3 avviser andre dager enn månedens første. Ukjent grad i V4-mapperen kan bli 100 %. Dette gjør ikke ukjente grader til støttede kontraktsverdier. En normalisert dato bekrefter heller ikke at scenarioet er gyldig.

I motsetning til V3-tjenesten, er det i V4-tjenesten ingen eksplisitt inngangskontroll av kullavhengig nedre og øvre uttaksalder. Dette beviser ikke at enhver dato kan innvilges.

EPS-flagg og registergrunnlag påvirker beregningen. V4 støtter simulering av endring ved eksisterende vedtak, i motsetning til Norsk Pensjon V2. Se [V4-mapperen][kilde-v4] og [typeutledningen][kilde-type].

Livsvarig offentlig AFP-dato erstatter ikke privat-AFP-valget i V3 eller [Norsk Pensjon V2](../norsk-pensjon/).

### Inntekter
Input til APIet kan inneholde en liste over antatt fremtidige inntekter i `fremtidigInntektListe`. Det kan være en antatt inntekt frem til første uttak, men også inntekter under uttak. I beregning av simulert alderspensjon brukes faktisk innrapportert pensjonsgivende inntekt fra skatt til og med [siste gyldige opptjeningsår](../#siste-gyldige-opptjeningsår), uansett hva som sendes som input av inntekter til tjenesten. For årene etter siste gyldige opptjeningsår brukes inntekter som angitt i input til tjenesten. Listen over fremtidige inntekter kan inneholde perioder med `fraOgMedDato` tilbake i tid, for å unngå "hull" i opptjeningen, for eksempel mellom siste gyldige opptjeningsår og simuleringstidspunktet.

### Livsvarig Offentlig AFP
Datoen som sendes inn i feltet `rettTilAfpOffentligDato`vil kunne påvirke tidligst mulig uttak av alderspensjon fra folketrygden. Dersom man ber om en simulering av uttak før normert pensjonsalder, og man i utgangspunktet har for lav opptjening til å kunne ta ut ved ønsket uttaksdato, vil livsvarig offentlig AFP kunne bidra til at man likevel kan ta ut ved ønsket uttaksdato. For at tjenesten skal ta med AFP i vilkårsvurderingen for tidliguttak må `rettTilAfpOffentligDato` være fylt ut, og ikke være senere enn uttaksdato. Det er tjenestepensjonsordningene som må sette datoen for når en person kommer til å få rett på livsvarig offentlig AFP ut fra vurderinger om når personen oppfyller vilkårkravene til livsvarig offentlig AFP. 

## Tolk resultat og NAU-forslag

HTTP 200 kan ha `simuleringSuksess=false`, blant annet ved utilstrekkelig opptjening eller trygdetid. Les `aarsakListeIkkeSuksess`.

V4 kan returnere et forslag til nært angitt uttak (NAU). Vurder datoene og graden i forslaget, og send en ny forespørsel for å få beregnet beløp for det valgte alternativet. Forslaget er ikke i seg selv en beløpsprognose.

Et vellykket AP-svar bekrefter ikke samtidig rett til uføretrygd eller andre ytelser. Les [forbeholdet om samlet AP- og uføregrad](../#uforetrygd), [felles beregningsforutsetninger](../#felles-forbehold) og [kildegrunnlaget](../#kildegrunnlag).

[swagger-v4]: {{ '/api/alderspensjon/simulering2025/simulering2025.html' | relative_url }}#/Alderspensjon%20V4/simulerAlderspensjon
[kilde-v4]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/alderspensjon/api/samhandler/acl/v4/AlderspensjonSpecMapperV4.kt#L21-L44
[kilde-type]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/alderspensjon/spec/OffentligSimuleringstypeDeducer.kt#L10-L44
