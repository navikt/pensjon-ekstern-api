---
title: Innhenting av tidsbegrenset offentlig AFP etterfulgt av AP for de født før 1963
permalink: /funksjonelle-omrader/simuleringer/samhandlere/afp-etterfulgt-av-ap/
---

[Simuleringer](../../) / [Samhandlere](../)

# Innhenting av tidsbegrenset offentlig AFP etterfulgt av AP for de født før 1963

Offentlige tjenestepensjonsordninger bruker tjenesten til veiledning om folketrygdberegnet tidsbegrenset offentlig AFP og påfølgende AP. Den beregner ikke livsvarig offentlig AFP, privat AFP eller ordningens egen TP-delytelse.

APIet ble utviklet for å kompensere for bortfallet av "Bytt bruker"-funksjonaliteten for tjenestepensjonsordningene.

[Åpne AFP etterfulgt av AP V0 i Swagger][swagger-afpap].

## Prosess og beregningsforutsetninger

1. Oppgi AFP-start, sivilstand, EPS, utenlandsår og inntekt før og under AFP etter kontrakten.
2. Nav beregner folketrygdberegnet AFP og påfølgende AP. Overgangen til helt AP legges ved normert pensjonsalder, normalt 67 år i det beskrevne før-1963-løpet.
3. Kontroller funksjonelt utfall og forutsetninger før resultatet brukes i veiledning.

Samhandleren velger ikke en fri senere AP-start i denne kontrakten. Mapperen bruker en intern spesifikasjon med 100 % AP. Dette betyr ikke at resultatets AFP-grad alltid er 100 %: inntekt under AFP kan redusere AFP-beløpet og påvirke beregnet AFP-grad.

Manglende inntekt fram til AFP erstattes i den analyserte mapperen med siste lignede inntekt. Inntekt under den etterfølgende AP-perioden settes til 0. Se [AFP→AP-mapperen][kilde-afpap].

## Målgruppe og alternative produkter

Produktformålet gjelder personer født før 1963. Dette må skilles fra hvilke årskullskontroller som faktisk finnes i API-inngangen; målgruppen alene beviser ikke en aktiv avvisningsregel. Se [validatoren][kilde-validator].

For bare AP, eventuelt med privat AFP, brukes [AP V3](../alderspensjon-v3/). Dette er et alternativt produkt, ikke et obligatorisk forberedende kall.

## Tolk resultatet og håndter feil

Kjente AFP-avslag og utilstrekkelig opptjening eller trygdetid kan gi HTTP 200 med `simuleringSuksess=false`. Les `aarsakListeIkkeSuksess`. Regelmotorfeil kan gå en annen feilbane enn ordinære negative vilkårsutfall.

Svaret er ikke en bekreftelse på at andre ytelser kan fortsette samtidig. Se [felles forbehold](../#felles-forbehold) og [kildegrunnlaget](../#kildegrunnlag).

### Simulering ved eksisterende uttak

- I Navs kalkulator får ikke en person født før 1963 som har uttak av alderspensjon fra folketrygden mulighet til å simulere AFP Offentlig etterfulgt av alderspensjon (kun endring av alderspensjon). I "intern kalkulator" (for saksbehandlere) er det mulig, men ikke mulig å sette/endre på sivilstand (sivilstand som vedtak er basert blir brukt).
- APIet "simuler AFP etterfulgt av AP" vil typisk feile dersom vedkommende har et vedtak basert på at sivilstand er ugift, og man som input til APIet angir at vedkommende er gift, OG at ektefelle/partner/samboer (EPS) enten har alderspensjon, eller har inntekt over 2G. Da vil regelmotoren returnere en feilmelding internt (`revurderingAlderspensjon2016 - regler validering kontroll merknader - VILKARSVEDTAK_KontrollerVilkarEPSFlyt.finnesVilkarsvedtakEPS_BN:UKJENT => RegelmotorValideringException`), og man vil eksternt få en RegelmotorValideringException.
- Ved samme case, men ved å sette EPS-input-parametrene til false, vil kallet gå bra (da har ikke EPS noen innvirkning på beregningen)

## Skill fra andre AFP-tjenester

Dette API-et er ikke [Foreta folketrygdberegnet AFP][swagger-foreta-afp]. Den separate simulatorinngangen `/pensjonssimulator/v0/simuler-folketrygdberegnet-afp` er også en annen operasjon. Se [oversikten over beslektede grunnlagstjenester](../../grunnlag-offentlig-tjenestepensjon/#andre-tjenester).

[swagger-afpap]: {{ '/api/alderspensjon/simuler-afp-etterfulgt-av-alder/afpogalder.html' | relative_url }}#/afp-etterfulgt-av-alderspensjon-controller/simulerAfpEtterfulgtAvAlderspensjonV0
[swagger-foreta-afp]: {{ '/api/afpoffentlig/foretaFolketrygdberegnetAfp.html' | relative_url }}
[kilde-afpap]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/afp/offentlig/tidsbegrenset/api/acl/v0/spec/AfpEtterfulgtAvAlderspensjonSpecMapperV0.kt
[kilde-validator]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/afp/offentlig/tidsbegrenset/api/acl/v0/spec/AfpEtterfulgtAvAlderspensjonSpecValidator.kt
[kilde-controller]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/afp/offentlig/tidsbegrenset/api/TpoAfpEtterfulgtAvAlderspensjonController.kt#L50-L145
