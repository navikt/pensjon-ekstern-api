---
title: Innhenting av alderspensjon og AFP privat, initiert av Norsk Pensjon
permalink: /funksjonelle-omrader/simuleringer/samhandlere/norsk-pensjon/
---

[Simuleringer](../../) / [Samhandlere](../)

# Innhenting av alderspensjon og AFP privat, initiert av Norsk Pensjon

Norsk Pensjon innhenter AP og eventuell privat AFP fra Nav gjennom en egen V2-profil. Kallretningen er **Norsk Pensjon → Nav**.

[Åpne Norsk Pensjon V2 i Swagger][swagger-np].

Dette er ikke samme prosess som når [Navs kalkulator innhenter private pensjonsavtaler fra Norsk Pensjon](../../privat-tjenestepensjon/). Da går kallet motsatt vei.

## Prosess og beregningsforutsetninger

1. Norsk Pensjon sender uttaksfaser, faseinntekter, sivilstand/EPS og utenlandsår.
2. `simulerPrivatAfp` avgjør om privat AFP skal inngå. Mapperen velger en førstegangsprofil, ikke en AP-endringsprofil.
3. Nav beregner scenarioet og returnerer funksjonelt resultat og eventuell status om tidligere eller løpende uttak.
4. Norsk Pensjon tolker resultatet før det brukes i veiledning.

Status om eksisterende uttak gjør ikke profilen til en endringssimulering.

Dersom APIet returnerer `harNaavaerendeUttak`=true og/eller `harTidligeUttak`=true, vil responsen kunne inneholde en simulert beregning av alderspensjon som ikke er korrekt, fordi den ikke tar hensyn til at uttak har vært/er startet. Det samme gjelder simulert beregning av AFP Privat dersom `harLoependePrivatAfp` i responsen er true. Merk at input-flagget `simulerPrivatAfp` styrer om beløp for simulert AFP Privat skal inkluderes i beregningen eller ikke, uavhengig av om man har en løpende AFP Privat.

## Regler og avgrensninger

| Tema | Oppførsel i den analyserte profilen |
| --- | --- |
| Uttaksfaser | Kjernen krever senere heltuttaksdato ved gradert eller 0 % førsteuttak. |
| Første grad | Ukjent grad kaster i mapperen, i motsetning til V3/V4s fallback til 100 %. |
| `heltUttak.grad` | Mapperen leser ikke graden fra objektet. Kjernen oppretter 100 %-fasen ved gradert eller 0 % førsteuttak. |
| Inntektsbeløp | Faseinntekter brukes i stedet for V4s framtidige inntektsliste. Utelatte fasebeløp blir 0. Den delte listevalidatoren dokumenterer ikke kontroll av negative fasebeløp når listen er tom. |
| Antall inntektsår | Null, 0 eller negativt `antallInntektsaarEtterHeltUttak` gir startdatoen i den analyserte datohjelperen, ikke en dokumentert avvisning. |
| Første uttaksdato | Må finnes og kan ikke være før dagens dato. V3s strengere krav om dato etter i dag og første dag i måneden er ikke samme inngangskontroll. |
| Alder og dato | Samme eksplisitte inngangskontroll av kullgrenser som V3 er ikke funnet. V2 bruker heller ikke V4s datonormalisering. Dette beviser ikke at enhver dato kan beregnes. |
| EPS og utland | Utelatte EPS-flagg blir false og utenlandsår blir 0. Samlet antall utenlandsår kan ikke uttrykke detaljerte utenlandsperioder. |

Se [mapperen][kilde-np] og [tjenesten][kilde-np-service]. Privat-AFP-beregning kan modellere opphør av uføretrygd før uttak. Dette er ikke faktisk opphør eller en full kontroll av AFP-rett. Les også [forbeholdet om samlet AP- og uføregrad](../#uforetrygd).

## Tolk resultatet

Les `suksess` og `problem`. Ved utilstrekkelig opptjening eller trygdetid kan HTTP 200 ha `suksess=false`.

Statusflagg som er false i et negativt resultat, er ikke bekreftede registerfunn om at personen mangler tidligere eller løpende pensjon.

Ukjent grad kan i den analyserte mapperbanen ende som `SERVERFEIL`/HTTP 500, fordi feilen kastes før tjenestens ordinære problemhåndtering. En definert problemkode er derfor ikke bevis på at alle feil faktisk når den tiltenkte mappingen.

Man kan prøve en gang til ved 5xx-feil. Feilene kan stamme fra feil i nettverk eller midlertidig utilgjengelighet internt på pensjon. Navs interne feil mappes til 5xx HTTP-koder og client feil til 4xx HTTP-koder, og det forventes at klienten kan prøve på nytt ved 5xx feil.

Se [felles forbehold](../#felles-forbehold) og [kildegrunnlaget](../#kildegrunnlag). En vellykket prognose er ikke et vedtak om individuell eller samtidig rett.

[swagger-np]: {{ '/api/alderspensjon/simulering2025/simulering2025.html' | relative_url }}#/Alderspensjon%20og%20privat%20AFP/simulerAlderspensjonOgPrivatAfpV2
[kilde-np]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/api/samhandler/np/v2/acl/spec/SimuleringSpecMapperForNorskPensjon.kt#L29-L95
[kilde-np-service]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/orch/AlderspensjonOgPrivatAfpService.kt#L34-L85
