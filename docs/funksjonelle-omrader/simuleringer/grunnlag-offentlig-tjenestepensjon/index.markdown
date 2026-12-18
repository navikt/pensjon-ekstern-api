---
title: Offentlige tjenestepensjonsordninger innhenter informasjon fra Nav for beregning av simulert offentlig tjenestepensjon
permalink: /funksjonelle-omrader/simuleringer/grunnlag-offentlig-tjenestepensjon/
---

[Simuleringer](../)

# Offentlige tjenestepensjonsordninger innhenter informasjon fra Nav for beregning av simulert offentlig tjenestepensjon

TP-ordningene bruker informasjon fra Nav til å beregne egne ytelser. Kallene kan være tilbakekall under [Navs innhenting av offentlig tjenestepensjon](../offentlig-tjenestepensjon/) eller inngå i ordningens eget veiledningsløp.

Velg årskull:

- [Født før 1963: grunnlag fra AP V3](#foer-1963)
- [Født fra og med 1963: beholdningsgrunnlag og supplerende opplysninger](#fra-1963)

Et mottatt grunnlag er ikke et ferdig TP-beløp eller en bekreftelse på rett til AFP eller AP.

<a id="foer-1963"></a>
## Født før 1963

TP-ordningen bruker [AP V3][swagger-v3] for å innhente simulert alderspensjon fra folketrygden som underlag for sin egen tjenestepensjonsberegning og samordning. Nav beregner AP; ordningen beregner selv tjenestepensjonen.

### Prosess og grunnlag fra V3

1. Ordningen sender ønskede uttaksdatoer, grader, framtidig inntekt og relevante familie- og utenlandsforutsetninger til V3.
2. Nav returnerer AP-prognosen og beregningsgrunnlaget. Responsen omfatter blant annet `pensjonsperioder`, `simuleringsdataListe`, `pensjonsbeholdningsperioder` og `alderspensjonFraFolketrygden`. Se Swagger for felter og periodisering.
3. Ordningen bruker relevante deler av svaret i sin egen beregning av tjenestepensjon og samordning.

Se [prosessbeskrivelsen for AP V3](../samhandlere/alderspensjon-v3/) for inputkontroller, endring av løpende uttak, privat-AFP-valget og tolkning av svaret. V3 kan gi HTTP 400 ved utilstrekkelig opptjening eller trygdetid. Et vellykket svar bekrefter ikke at andre ytelser kan fortsette samtidig, se [forbeholdet om samlet AP- og uføregrad](../samhandlere/#uforetrygd).

### Tidsbegrenset offentlig AFP før AP

Dersom ordningen trenger folketrygdberegnet tidsbegrenset offentlig AFP etterfulgt av AP, brukes [den separate AFP→AP-prosessen](../samhandlere/afp-etterfulgt-av-ap/). Dette er et annet produkt enn AP V3 og erstatter ikke ordningens egen TP-beregning.

Beholdningsgrunnlaget for livsvarig offentlig AFP i neste del gjelder ikke tidsbegrenset offentlig AFP for dette årskullet.

<a id="fra-1963"></a>
## Født fra og med 1963

For disse årskullene innhenter ordningen beholdningsgrunnlag og eventuelle supplerende opplysninger for å beregne offentlig tjenestepensjon og livsvarig offentlig AFP. Ved behov for en AP-prognose brukes [AP V4](../samhandlere/alderspensjon-v4/), ikke V3.

### Velg underlag

| Behov | Tjeneste fra Nav | Ordningens ansvar |
| --- | --- | --- |
| Beregne livsvarig offentlig AFP | [Simulert AFP-beholdningsgrunnlag][swagger-afpgrunnlag] | Beregne AFP-beløpet og håndtere egne vilkår og forutsetninger |
| Beregne samordning av alderspensjon opptjent før 2020 (APOF2020, også omtalt som oppsatt brutto) | [Simulert folketrygdbeholdning V1][swagger-beholdning] | Beregne samordningsfradrag og egen TP-delytelse |
| Finne mulig AP-start | [Tidligst mulig uttak V1 (TMU)][swagger-tmu] | Tolke dato og grad med forbeholdene nedenfor og kontrollere det valgte AP-scenarioet |
| Vurdere AFP-vilkår | Opplysninger om uføretrygd, privat AFP og ved behov ytelsesperioder | Vurdere vilkårene med medlems- og arbeidsgiveropplysninger |

Kallene er betinget av hvilke ytelser ordningen beregner. Ikke alle forekommer i hvert simuleringskall.

### Simulert AFP-beholdningsgrunnlag

Ordningen henter grunnlaget og beregner selv livsvarig offentlig AFP. API-et returnerer ikke et ferdig AFP-beløp.

Registerinntekter kan overstyre oppgitt framtidig inntekt. Manglende inntekt for året før kan gi hull i prognosen. Grunnlag etter siste kjente G-endring er ifølge [kontrakten][swagger-afpgrunnlag] ikke lønnsvekstregulert.

### Folketrygdbeholdning bekrefter ikke AP-rett

Folketrygdbeholdning V1 bruker en intern 100 %-AP-modell med `ignoreAvslag=true`. Beholdning kan dermed beregnes selv om ordinære AP-vilkår ikke er oppfylt. Dette er en tilsiktet produktforskjell, ikke bare en manglende UI-kontroll.

Inputkontrollene gjelder fortsatt. Andre uttaksdager flyttes til neste måneds første før datoen kontrolleres mot framtid og kullgrenser. Inntektslisten kontrolleres for negativt beløp, duplikate startdatoer og andre startdager enn månedens første.

EPS-flagg brukes til å utlede sivilstatus. Dette er ikke samme grunnlag som TMUs faste ugiftprofil. Et samlet antall utenlandsår kan heller ikke uttrykke kalkulatorenes detaljerte perioder med land og arbeid.

Resultatet er grunnlag for ordningens samordning, ikke dens ferdige delytelse eller et positivt AP-vilkårsutfall. Se [beholdningstjenesten][kilde-beholdning].

<a id="tmu-forbehold"></a>
### TMU-resultatet har egne forbehold

Ekstern TMU V1 bruker `onlyVilkaarsproeving=true` og vilkårsprøver uten å beregne pensjonsbeløp. Den har andre forutsetninger enn kalkulatorens personlige TMU-løp. [Mapperen setter ugift og begge EPS-flagg false][kilde-tmu-map]. Ukjent eller utelatt grad blir 100 %. Tjenesten slår opp fødselsdato. Rettighetsdato for livsvarig offentlig AFP kan inngå, men privat AFP er ikke et eget inputscenario.

Analysen viser en kodebane der fasaden returnerer et problem, men TMU-tjenesten likevel bruker kandidatdatoen uten å føre problemet videre i svaret. Underliggende inntektskontroll kan altså være aktiv selv om feilen ikke når konsumenten.

I enkelte uføre-/AFP- og normaldergrener kan alternativet dessuten ha en annen grad enn den opprinnelige spesifikasjonen, mens API-resultatet bygger graden fra den opprinnelige spesifikasjonen. Dato og grad er da ikke nødvendigvis hentet fra samme søkeforutsetning. Se [TMU-tjenesten][kilde-tmu].

En feilfri TMU-dato er derfor ikke alene et sikkert positivt vilkårsutfall for akkurat den returnerte graden. Følg opp med [AP-simulering](../samhandlere/) med de valgte datoene og graden, og kontroller funksjonelt utfall. Dette erstatter ikke kontroll av andre samtidige ytelser.

<a id="klp"></a>
### Underlag for KLPs AFP-vilkårsvurdering

KLPs beskrevne vurdering omfatter opptjenings-/stillingsvilkår med overgangsregler for aktuelle årskull, uføretrygd etter 62 år, privat AFP, betinget tjenestepensjon og alderspensjon etter særaldersgrense.

KLP supplerer ved behov grunnlaget med opplysninger fra Nav om sykepenge-, AAP- og uføreperioder. Dette er ikke en ferdig AFP-rettighetsvurdering fra Nav. Disse kontrollene skal ikke tilskrives SPK og Storebrand eller forveksles med Navs AP-vilkårsprøving.

Tilgjengelige kontrakter omfatter [uføretrygd i forbindelse med offentlig AFP][swagger-ufore], [privat AFP][swagger-privat-afp] og [ytelseshistorikk][swagger-historikk]. Løsningsbeskrivelsen oppgir ikke en entydig operasjonskobling for alle periodeoppslagene. Dette er derfor ikke en fullstendig teknisk kallkontrakt for KLP.

<a id="andre-tjenester"></a>
## Skill fra andre beholdnings- og AFP-tjenester

«Simuler folketrygdbeholdning» er ikke samme tjeneste som [Beregn folketrygdbeholdning][swagger-beregn-beholdning].

[AFP etterfulgt av AP V0](../samhandlere/afp-etterfulgt-av-ap/) er ikke [Foreta folketrygdberegnet AFP][swagger-foreta-afp]. Det finnes også en separat simulatorinngang, `POST /pensjonssimulator/v0/simuler-folketrygdberegnet-afp`, i det undersøkte kodegrunnlaget. Den mangler en egen operasjon i den samlede Swagger-filen her. Se [controlleren][kilde-ftb-afp].

Disse inngangene må ikke kobles til hverandres Swagger-kontrakter som om de var samme tjeneste.

## Kildegrunnlag

Grunnlags- og TMU-beskrivelsene bygger på den utvidede regelanalysen ved simulatorrevisjon `bccefc853c262432a5c7beec829e3240b1c5e383`. KLP-beskrivelsen bygger på løsningsbeskrivelsene fra team Planlegge pensjon per november 2026. Det er ikke nye produksjonstester eller en juridisk vurdering. Se [kildeavgrensningen for området](../#kilder).

[swagger-afpgrunnlag]: {{ '/api/afpgrunnlagbeholdning/afp-grunnlag-beholdning.html' | relative_url }}#/default/simuler
[swagger-v3]: {{ '/api/alderspensjon/simulering2025/simulering2025.html' | relative_url }}#/Alderspensjon%20V3/simulerAlderspensjonV3
[swagger-beholdning]: {{ '/api/alderspensjon/simulering2025/simulering2025.html' | relative_url }}#/Beholdning/simulerFolketrygdbeholdning
[swagger-tmu]: {{ '/api/alderspensjon/simulering2025/simulering2025.html' | relative_url }}#/Uttak/tidligstMuligUttak
[swagger-ufore]: {{ '/api/uforetrygd/Uforetrygd.html' | relative_url }}
[swagger-privat-afp]: {{ '/api/afpprivat/AfpPrivat.html' | relative_url }}
[swagger-historikk]: {{ '/api/ytelsehistorikk/ytelsehistorikk.html' | relative_url }}
[swagger-beregn-beholdning]: {{ '/api/alderspensjon/folketrygdbeholdning/folketrygdbeholdning.html' | relative_url }}
[swagger-foreta-afp]: {{ '/api/afpoffentlig/foretaFolketrygdberegnetAfp.html' | relative_url }}
[kilde-beholdning]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/beholdning/FolketrygdBeholdningService.kt
[kilde-tmu]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/uttak/UttakService.kt#L30-L97
[kilde-tmu-map]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/uttak/api/acl/UttakSpecMapperV1.kt
[kilde-ftb-afp]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/afp/folketrygdberegnet/api/direct/TpoFolketrygdberegnetAfpController.kt
