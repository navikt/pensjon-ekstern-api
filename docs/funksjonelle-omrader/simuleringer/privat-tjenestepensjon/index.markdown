---
title: Navs kalkulator innhenter privat tjenestepensjon
permalink: /funksjonelle-omrader/simuleringer/privat-tjenestepensjon/
---

[Simuleringer](../)

# Navs kalkulator innhenter privat tjenestepensjon

Nav innhenter prognoser for private og individuelle pensjonsavtaler fra Norsk Pensjon for samlet visning i innbyggerkalkulatoren. Dette omfatter også private avtaler hos Storebrand. Kallretningen er **Nav → Norsk Pensjon**.

Dette er ikke samme prosess som når [Norsk Pensjon innhenter AP og eventuell privat AFP fra Nav](../samhandlere/norsk-pensjon/).

(TODO: referer til Norsk Pensjons swagger doc)

## Prosess

1. Brukeren gir avtalesamtykke og velger uttaksscenario. Frontend sender inntekt, uttaksopplysninger, sivilstand og EPS til kalkulator-backend.
2. Backend henter målpersonen og oversetter aldre til kalenderdatoer før forespørselen sendes til Norsk Pensjon.
3. Norsk Pensjon returnerer pensjonsavtaler med utbetalingsperioder og informasjon om utilgjengelige innretninger. Norsk Pensjons videre leverandørkall er ikke kartlagt her.
4. Backend filtrerer avtaler og identifiserer manglende beregninger.
5. Frontend viser private pensjonsbeløp, avtaledetaljer og eventuelle leverandørvarsler sammen med øvrig pensjon.

Frontend kaller `POST /api/v3/pensjonsavtaler` i kalkulator-backend. Dette er en kalkulatorintern inngang, ikke Navs eksterne simulerings-API for Norsk Pensjon.

## Beregningsforutsetninger og resultat

Den analyserte [frontendbuilderen][kilde-frontend] sender én uttaksperiode med `grad=100`, fra enten gradert eller helt uttak. At backendkontrakten har en liste, betyr ikke at frontend sender begge AP-fasene eller viderefører den graderte AP-prosenten.

Backend setter `harAfp=false` og `oenskesSimuleringAvFolketrygd=false` i forespørselen til Norsk Pensjon. Innhentingen bestiller derfor ikke en ny Nav-simulering av AP eller AFP gjennom Norsk Pensjon.

Resultatet består av avtaler og utbetalingsperioder, ikke bare ett registerbeløp. Utbetalingsperiodene kan ha startalder, sluttalder, grad og årlig utbetaling. Manglende leverandørresultater må skilles fra beregnet nullbeløp. Backend returnerer også `utilgjengeligeSelskap`.

Forutsetningene her gjelder private avtaler. [Offentlig tjenestepensjon fra KLP, SPK og Storebrand](../offentlig-tjenestepensjon/) følger et annet løp.

## Kilder og kontraktsavgrensning

Beskrivelsen bygger på sekvenskartleggingen av innbyggerkalkulatoren ved backendrevisjon `c2a5d4655bd8252f287a73ac31cb7fa8a8881b5f` og frontendrevisjon `b2421ca716c071c786f9482be9b5c9dc45ad5cb4`. Se [requestmapperen][kilde-request] og [avtaletjenesten][kilde-service].

Det er ikke dokumentert en egen Swagger-kontrakt for dette utgående Norsk Pensjon-kallet i denne API-katalogen. [Swagger for Norsk Pensjon V2][swagger-np] beskriver den motsatte kallretningen og skal ikke brukes som kontrakt for innhentingen her.

Dette er kodeanalyse, ikke en ny produksjonstest eller en bekreftelse på individuell rett. Se [kildeavgrensningen for området](../#kilder).

[kilde-request]: https://github.com/navikt/pensjonskalkulator-backend/blob/c2a5d4655bd8252f287a73ac31cb7fa8a8881b5f/src/main/kotlin/no/nav/pensjon/kalkulator/avtale/client/np/rest/acl/NorskPensjonSpecMapper.kt
[kilde-service]: https://github.com/navikt/pensjonskalkulator-backend/blob/c2a5d4655bd8252f287a73ac31cb7fa8a8881b5f/src/main/kotlin/no/nav/pensjon/kalkulator/avtale/PensjonsavtaleService.kt#L15-L20
[kilde-frontend]: https://github.com/navikt/pensjonskalkulator-frontend-monorepo/blob/b2421ca716c071c786f9482be9b5c9dc45ad5cb4/apps/ekstern/src/state/api/utils.ts
[swagger-np]: {{ '/api/alderspensjon/simulering2025/simulering2025.html' | relative_url }}#/Alderspensjon%20og%20privat%20AFP/simulerAlderspensjonOgPrivatAfpV2
