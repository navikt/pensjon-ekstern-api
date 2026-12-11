---
title: Navs kalkulator innhenter offentlig tjenestepensjon
permalink: /funksjonelle-omrader/simuleringer/offentlig-tjenestepensjon/
---

[Simuleringer](../)

# Navs kalkulator innhenter offentlig tjenestepensjon

Navs innbyggerkalkulator innhenter simulert offentlig tjenestepensjon for personer født i 1963 eller senere fra KLP, SPK og Storebrand. Arbeidsdelingen og leverandørforskjellene nedenfor bygger på løsningsbeskrivelsene per november 2026.

[Åpne TPO V2 i Swagger][swagger-tpo]. Dette er en kontraktsmal, ikke en bekreftelse på hva hver leverandør har implementert. Leverandøren må dokumentere sin konkrete tjeneste.

<a href="tjenestepensjon.svg"><img src="tjenestepensjon.svg" style="width: 100%; height: auto;" alt="Frontend samler valg og samtykke. Backend tilrettelegger, simulatoren velger leverandørkandidater, og leverandøren beregner med eventuelle tilbakekall til Nav. Nav bearbeider resultatet. Private avtaler hentes separat fra Norsk Pensjon."></a>

Diagrammet kan åpnes i full størrelse. Prosessen er også beskrevet nedenfor.

## Fra brukerens valg til leverandørens beregning

1. Frontend samler brukerens scenario og samtykke. Kalkulator-backend tilrettelegger bestillingen; den velger ikke mellom KLP, SPK og Storebrand.
2. Nav beregner AP og den offentlige AFP-prognosen som inngår i kalkulatorløpet, med de aktuelle forutsetningene. Dette betyr ikke at kalkulatoren bruker samhandlernes eksterne AP-/TMU-endpoints.
3. Pensjonssimulator henter TP-forhold og prioriterer støttede ordninger. Manglende dato for siste opptjening kommer først, deretter nyeste opptjeningsdato. Ved like datoer eller flere manglende datoer er ingen eksplisitt sekundærsortering beskrevet; rekkefølgen fra TP-registeret avgjør.
4. Simulatoren sender bestillingen til leverandøren for første aktuelle kandidat. Ved svar om «ikke siste ordning» prøver den neste kandidat, til et resultat foreligger eller kandidatene er brukt opp. Dette er ikke et generelt retry ved enhver teknisk feil.
5. Leverandøren beregner tjenestepensjonen og henter nødvendig underlag. Se [ordningenes innhenting av informasjon fra Nav](../grunnlag-offentlig-tjenestepensjon/).
6. Nav bearbeider leverandørsvaret til månedsbeløp som kalkulatoren viser. [Private pensjonsavtaler innhentes separat fra Norsk Pensjon](../privat-tjenestepensjon/).

Den eldre TPO-beskrivelsen omtaler et mulig SPK-oppslag for å finne siste ordning. Ifølge den nyere løsningsbeskrivelsen er denne tjenesten ikke tatt i bruk; kandidatvalget skjer fra TP-registerets opplysninger.

## Bestilling, AFP og betinget tjenestepensjon

| Tema | KLP | SPK | Storebrand |
| --- | --- | --- | --- |
| Hva Nav bestiller | Alle ytelsestyper med 100 % fra ønsket dato | Utvalgte ytelsestyper etter AFP-valget | Alle ytelsestyper med 100 % fra ønsket dato |
| Betydningen av AFP-valget for bestillingen | Endrer ikke bestillingen direkte | Med AFP velges betinget tjenestepensjon bort; uten AFP velges offentlig AFP bort | Endrer ikke bestillingen direkte |
| Betinget tjenestepensjon i beløpet Nav sender til kalkulatoren | Tas ut | Kan inngå; informasjon om dette følger med | Tas ut |
| Startdato for oppgitt nåværende årsinntekt fra Nav | Dagens dato | 1. januar året før | 1. januar året før |
| AFP-vilkårsvurdering ved simulering | Flere medlems-, opptjenings- og ytelsesvilkår | Ikke utover aktivt medlemskap ifølge kilden | Ikke utover aktivt medlemskap ifølge kilden |

100 % i denne tabellen gjelder TP-bestillingen, ikke AP-graden i en annen forespørsel. Et AFP-beløp uten full vilkårsvurdering er ikke en bekreftelse på AFP-rett.

KLPs [vilkårsoppslag og bruk av grunnlag fra Nav](../grunnlag-offentlig-tjenestepensjon/#klp) må skilles fra SPKs og Storebrands behandling. TPO-siden beskriver også et framtidig ønske om å bruke AFP-beløp fra ordningene i Navs beregning av tidlig uttak. Dette betyr ikke at et AFP-beløp i dagens TP-svar automatisk brukes på nytt i AP-/TMU-beregningen.

## Hvorfor beregnede beløp kan være ulike

Pensjonsgivende inntekt i folketrygden (PGI) er ikke det samme som pensjonsgivende lønn i en offentlig medlemsstilling. Overstyrt inntekt i Navs kalkulator kan derfor få en annen virkning enn et tilsynelatende tilsvarende valg i leverandørens kalkulator.

KLP kombinerer medlems-/stillingshistorikk med inntektsopplysningene fra forespørselen og bygger framtidige stillingsperioder. Før AFP-grunnlaget etterspørres, bygger KLP en inntektsserie med nåværende stilling fra 1. januar året før og forventede inntekter deretter. Forventet inntekt 0 kan modellere at medlemmet slutter i stillingen. Dette er en KLP-forutsetning, ikke en generell betydning av 0 hos alle leverandører.

SPK og Storebrand bruker den mottatte framtidige inntektslisten som underlag i de beskrevne AFP-/samordningskallene. Det betyr ikke at PGI automatisk blir pensjonsgrunnlaget for alle TP-delytelser.

Kildene gir ikke grunnlag for én generell påstand om virkningen av alle ikke-null inntektsendringer på hver KLP-delytelse. Ved sammenligning må du kontrollere hvilken inntekt hver delytelse faktisk beregnes fra, og skille dette fra inntekten som sendes tilbake til Nav for AFP- eller samordningsgrunnlag.

| Beregning | KLP | SPK | Storebrand |
| --- | --- | --- | --- |
| Tilvekst i påslagspensjon ved arbeid etter uttak | Ikke inkludert i API-simulering eller egen kalkulator ifølge kilden | Inkludert i egen kalkulator, ikke i API-simulering | Ikke inkludert i API-simulering eller eget grensesnitt ifølge kilden |
| Årlig samordningsoppgjør for APOF2020 | Ikke inkludert i simulering | Inkludert i API-simulering og egen kalkulator | Ikke inkludert i simulering |

For APOF2020 beskriver kildene foreløpig samordning med forskuttert folketrygdopptjening basert på 5 G fram til 67 år, med senere omregning og oppgjør. Skill løpende ytelse fra engangsoppgjør og fra hva simuleringssvaret viser. Ulik periodisering av første uttaksår og senere omregninger kan også gi ulik framstilling.

Planlagt støtte for ny tilvekst skal ikke tolkes som allerede implementert. Kildenes uavklarte punkter om overgangstillegg og tidligpensjon er heller ikke grunnlag for å konkludere med at ytelsene ikke støttes.

## Resultat og visning

Kontroller resultatlistene og årsakene, ikke bare HTTP-status. TPO V2-malen beskriver blant annet HTTP 200 med tomme lister når simulering ikke er mulig. `IKKE_SISTE_ORDNING` og `SISTE_ORDNING_IKKE_AVKLART` er forskjellige utfall.

I kalkulatoren må et beregnet beløp skilles fra tom beregning, ikke-medlemskap, en ordning som ikke støttes, teknisk feil i TP-svaret og feil i selve API-kallet. Kassenavnet kan være kjent ved enkelte feil, men ikke ved andre. Den konkrete ordlyden i kalkulatorens varsler kommer fra Sanity og er ikke en stabil API-feilmelding.

Storebrand er leverandør for flere pensjonskasser. BKP, PKH og EKP har egne navn i visningen. Dette er noe annet enn private Storebrand-avtaler, som hentes via Norsk Pensjon.

## Kilder

Prosessen bygger på [TPO-dokumentasjonen](https://navikt.github.io/pensjon-tpo-dok/) og løsningsbeskrivelsene «Innhenting og visning av offentlig tjenestepensjon fra Storebrand Pensjonstjenester, SPK og KLP» og «Simulering av offentlig tjenestepensjon hos Storebrand Pensjonstjenester, SPK og KLP» fra team Planlegge pensjon.

Leverandørbeskrivelsene er kildebaserte øyeblikksbilder per november 2026, ikke nye kontroller av produksjonstjenestene. En kontraktsmal beviser ikke at alle leverandører prøver samme vilkår. Se [kildeavgrensningen for området](../#kilder).

[swagger-tpo]: https://navikt.github.io/pensjon-tpo-dok/api/offentligtjenestepensjon/v2/tjenestepensjon.html#/default/simuler
