---
title: Simuleringer
permalink: /funksjonelle-omrader/simuleringer/
---

[Pensjon – eksterne API-er]({{ '/' | relative_url }})

# Simuleringer

Her finner du prosessene for simulert alderspensjon (AP), avtalefestet pensjon (AFP) og tjenestepensjon (TP). Velg prosess for å finne relevante API-er, Swagger-lenker, regler og beregningsforutsetninger.

## Velg prosess

| Prosess | Innhold |
| --- | --- |
| [Samhandlere innhenter simulert alderspensjon og AFP](samhandlere/) | Egne undersider for AP V3, tidsbegrenset offentlig AFP etterfulgt av AP, AP V4 og Norsk Pensjons AP-/privat-AFP-simulering |
| [Navs kalkulator innhenter privat tjenestepensjon](privat-tjenestepensjon/) | Private og individuelle pensjonsavtaler fra Norsk Pensjon |
| [Navs kalkulator innhenter offentlig tjenestepensjon](offentlig-tjenestepensjon/) | Valg av ordning, KLP/SPK/Storebrand, beregningsforskjeller og resultatvisning |
| [Offentlige tjenestepensjonsordninger innhenter informasjon fra Nav for beregning av simulert offentlig tjenestepensjon](grunnlag-offentlig-tjenestepensjon/) | AFP-beholdningsgrunnlag, folketrygdbeholdning, TMU og supplerende ytelsesopplysninger |

En simulering er en prognose, ikke et vedtak om rett til pensjon. Et beregnet beløp bekrefter ikke at andre ytelser kan fortsette samtidig. Les særlig [forbeholdet om samlet AP- og uføregrad](samhandlere/#uforetrygd).

<a id="kilder"></a>
## Kilder og avgrensning

Prosessene bygger på [Pensjonssimulator-wikien](https://github.com/navikt/pensjonssimulator/wiki) og [dokumentasjonen av samhandling med TP-ordningene](https://navikt.github.io/pensjon-tpo-dok/). Leverandørforskjellene bygger også på team Planlegge pensjons løsningsbeskrivelser for innhenting og simulering av offentlig tjenestepensjon hos SPK, KLP og Storebrand, med status per november 2026.

API-ene har ulike inputkontroller, beregningsforutsetninger og svarprofiler. Dokumentasjonen skiller disse fra Nav-kalkulatorenes valgfiltre og leverandørenes egne vilkårsvurderinger.
