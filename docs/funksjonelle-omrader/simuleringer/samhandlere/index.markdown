---
title: Samhandlere innhenter simulert alderspensjon og AFP
permalink: /funksjonelle-omrader/simuleringer/samhandlere/
---

[Simuleringer](../)

# Samhandlere innhenter simulert alderspensjon og AFP

Nav tilbyr ulike simulerings-API-er til offentlige tjenestepensjonsordninger og Norsk Pensjon, typisk for visning av alderspensjon fra folketrygden i sine systemer, for en helhetlig veiledning av pensjon. Informasjon fra Nav som offentlige tjenestepensjonsordninger trenger for å kunne simulere sine egne tjenestepensjons-ytelser, er beskrevet [i en egen seksjon](../grunnlag-offentlig-tjenestepensjon/). Velg inngang ut fra årskull, ytelse og uttaksscenario. AP V3 og V4 har ulike funksjonelle kontrakter, ikke bare ulike versjonsnumre.

## Velg prosess

| Prosess | Konsument og formål |
| --- | --- |
| [Innhenting av alderspensjon for de født før 1963 (V3)](alderspensjon-v3/) | Offentlige TP-ordninger innhenter AP, eventuelt med privat AFP eller som endring av løpende uttak |
| [Innhenting av tidsbegrenset offentlig AFP etterfulgt av AP for de født før 1963](afp-etterfulgt-av-ap/) | Offentlige TP-ordninger innhenter folketrygdberegnet offentlig AFP og påfølgende AP |
| [Innhenting av alderspensjon for de født fra og med 1963 (V4)](alderspensjon-v4/) | Offentlige TP-ordninger innhenter AP, eventuelt med offentlig AFP-dato som forutsetning |
| [Innhenting av alderspensjon og AFP privat, initiert av Norsk Pensjon](norsk-pensjon/) | Norsk Pensjon innhenter AP og eventuell privat AFP gjennom sin egen V2-profil |

<object data="samhandler.svg" type="image/svg+xml" style="width: 100%; aspect-ratio: 960 / 770;" title="Samhandlerens valg av simulerings-API med lenker til Swagger">
  <a href="samhandler.svg"><img src="samhandler.svg" style="width: 100%; height: auto;" alt="Samhandler velger mellom AP V3, AP V4, AFP etterfulgt av AP og Norsk Pensjon V2. TMU er et mulig forberedende kall. Alle resultatene må tolkes før de brukes i veiledningen."></a>
</object>

API-navnene i figuren lenker til Swagger. [Åpne figuren i full størrelse](samhandler.svg). Produktene er alternativer, ikke en kjede av obligatoriske kall.

## Felles prosess

1. Velg riktig API og fastsett uttaksdatoer, grader, forventet inntekt og relevante familie- og utenlandsforutsetninger.
2. Bruk eventuelt [tidligst mulig uttak (TMU)](../grunnlag-offentlig-tjenestepensjon/#tmu-forbehold) som underlag for valg av AP-start. TMU returnerer ikke en pensjonsprognose.
3. Kall den valgte simuleringsoperasjonen og kontroller både HTTP-status og funksjonelt resultat.
4. Vis resultatet sammen med relevante forutsetninger og begrensninger. Kontroller særlig ytelser som er forutsatt å løpe samtidig.

<a id="uforetrygd"></a>
## Uføretrygd og AP med samlet grad over 100 %

Det er ingen aktiv generell kontroll av `AP-grad + uføregrad ≤ 100 %` i implementasjonen AP V3/V4- og Norsk Pensjon V2-løpene.

Eksempel: 60 % gradert uføretrygd og 50 % AP før 67 år gir en sum på 110 %. Hver grad kan være et gyldig enkeltvalg uten at API-et avviser summen. Et vellykket AP-svar bekrefter ikke at begge ytelsene kan utbetales slik samtidig. Uføretrygd inngår ikke som en samlet parallell utbetalingsprognose i AP-svaret.

Konsumenten bør kontrollere hvilke ytelser som er forutsatt å løpe på uttaksdatoen, og gjøre eventuelt opphør eksplisitt. Privat-AFP-beregning kan modellere opphør av uføretrygd før uttaket; dette er ikke faktisk opphør eller en bekreftelse på AFP-rett.

Navs innbyggerkalkulator og saksbehandlerkalkulator har ulike valgfiltre. Saksbehandlerens beskrevne filter før 67 år beholder 100 % AP, selv om andre grader begrenses mot uføregraden. Filteret er derfor ikke en generell sumkontroll. Ikke generaliser 67-årsfilteret til en universell aldersgrense for alle kull.

## Opptjening fra Uføretrygd
Nav tar hensyn til eksisterende uføretrygd også ved simulering av fremtidig pensjonsbeholdning. Simuleringen bruker registrert uførehistorikk og opptjeningsgrunnlag, separat fra inntektene som oppgis som input til API-kallene.

Eksempel: En person som er 57 år var i arbeid med 600 000 i lønn frem til i fjor, før personen ble 100% ufør (og mottar 100% uføretrygd fra Nav), og per nå ikke har noen arbeidsinntekt.  I dette tilfellet skal man som input til API-kall for simulering av alderspensjon oppgi 0 kroner i fremtidig pensjonsgivende inntekt, forutsatt at personen heller ikke har annen pensjonsgivende inntekt. Man skal ikke legge inn uføretrygden, tidligere lønn eller en beregnet erstatningsinntekt for å gjenskape uføreopptjeningen.

Historisk uføreopptjening håndteres gjennom Navs registrerte opptjeningsgrunnlag og beholdninger. Fremtidig uføreopptjening beregnes fra uføregrunnlaget, ikke fra beløpet personen får utbetalt i uføretrygd. Tidligere årslønn på 600 000 kroner er derfor ikke alene nok til å fastslå opptjeningen.

Det er samtidig forskjell på hvor lenge uføretrygden løper, og hvor lenge den gir opptjening til pensjonsbeholdningen. Uføreopptjeningen beregnes p.t. til og med kalenderåret personen fyller 61 år. Man skal derfor ikke forutsette ti nye år med uføreopptjening fra 57 til 67 år.

Uførepensjon fra tjenestepensjonsordningen skal heller ikke automatisk legges til inntektslisten. Skattepliktig personinntekt og pensjonsgivende inntekt er forskjellige størrelser.

<a id="felles-forbehold"></a>
## Felles forbehold ved sammenligning

| Tema | Hva konsumenten må ta hensyn til                                                                                                                                                                                               |
| --- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 75-årsgrense | Nav-kalkulatorens startsidesperre etter 75-årsmåneden er noe annet enn øvre alder ved ønsket uttak. Den er ikke en generell ekstern API-regel.                                                                                 |
| Uttaksfaser | Kjernen krever senere heltuttaksdato ved gradert/0 % uttak. At første fase aksepteres, betyr ikke at alle senere faser er gyldige.                                                                                             |
| Utland | Et samlet antall utenlandsår kan ikke uttrykke land, datoer og arbeid som Nav-kalkulatorenes detaljerte perioder. Det kan gi annet trygdetidsgrunnlag.                                                                         |
| Andre ytelser | Fravær av statusfelt om omstillingsstønad eller gjenlevendeytelse bekrefter ikke at disse kan fortsette samtidig med AP. Gjenlevenderett som del av AP er et annet forhold.                                                    |
| Eksisterende vedtak | V3/V4 støtter simulering av endring ved eksisterende vedtak, mens Norsk Pensjon V2 ikke gjør det. Samme person og samme synlige input betyr derfor ikke nødvendigvis samme grunnlag.                                           |
| Endring av grad | Tolv måneder mellom enkelte gradsendringer er ikke et generelt intervallkrav for alle endringer. Kjernens behandling ved AP-endring må skilles fra UI-kontroller og beholdningsmodus.                                          |
| Apotekere | Nav-kalkulatoren har egne AFP-valg og avgrenser TP-innhenting. AP-API-ene velger ikke automatisk samme scenario. En TP-sperre er ikke en generell AP-avvisning eller bevis på støtte for alle apoteker-/årskullskombinasjoner. |

Inputvalidering, negativt vilkårsutfall, en modellert forutsetning og mangelfull feilvidereføring er forskjellige forhold. Nav-kalkulatorens valgfiltre er ikke i seg selv API-regler. EPS betyr ektefelle/partner/samboer; krav og standardverdier varierer mellom inngangene.

Se [håndteringen av AP-endring][kilde-endring] og [Nav-kalkulatorens TP-avgrensning][kilde-apoteker].

## Begreper
### Siste gyldige opptjeningsår
- et viktig konsept som brukes i forbindelse med beregning av simulert alderspensjon fra folketrygden
- en applikasjonsparameter i pensjonsfaglig kjerne i Nav
- oppdateres i forbindelse med godskriving av tilvekst til beholdning, oppdatering gjennomføres siste fredag i november hvert år
- brukes for å avgjøre hvilken opptjening skal inkluderes i beregningen av en brukers ytelse
- fra og med siste helgen i november vil det bli beregnet en beholdningsperiode fra og med 1. januar året etter
- Det er et krav om at opptjening kun skal kunne lagres for foregående år eller tidligere. Det vil si at vi fra og med 1. januar (feks 2027) vil kunne ta imot opptjeninger for året før (feks 2026). Men denne opptjeningen vil først godskrives beholdningen fra 1. januar året etter (feks 2028) i november inneværende år (feks 2027).

## Kildegrunnlag

[Pensjonssimulator-wikien](https://github.com/navikt/pensjonssimulator/wiki) og [kildeavgrensningen for området](../#kilder).

[kilde-core]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/core/SimulatorCore.kt#L67-L88
[kilde-endring]: https://github.com/navikt/pensjonssimulator/blob/bccefc853c262432a5c7beec829e3240b1c5e383/src/main/kotlin/no/nav/pensjon/simulator/core/endring/EndringValidator.kt#L20-L58
[kilde-apoteker]: https://github.com/navikt/pensjonskalkulator-backend/blob/c2a5d4655bd8252f287a73ac31cb7fa8a8881b5f/src/main/kotlin/no/nav/pensjon/kalkulator/tjenestepensjonsimulering/fra1963/TjenestepensjonSimuleringService.kt#L18-L33
