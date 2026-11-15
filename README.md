# forskningssok

Entitet-sentrisk litteratursøk — vertikal #4 av samme mal som `bruktmarked` /
`teknisk-enhets-sok` / `rollesok` (skjelettet: `vertikal-sok-mal`). Omdøpt 2026-09-02 fra
`nefrokalsinose-sok`: arkitekturen var alt ~90 % domeneagnostisk, navnet løy ikke lenger om
det (se [[prosjekt/idebank/29-forskningssok-rammeverk]]). **Siden 2026-09-04 er den siste
tideler også ute av koden:** fagfeltet er en datafil (`profiler/*.toml`), valgt med
`FORSKNINGSSOK_PROFIL`, og ingen Python-modul i repoet bærer et fagfelt-spesifikt ord i
kjørende kode. Denne INSTANSEN er fortsatt fiskehelse-scopet — det er profilen som er valgt,
ikke en begrensning i koden. Se §Domeneprofilen som datafil.

Bygget for Ulven (marinbiolog, firma skanner 500 fisk/t med ultralyd) — svimmel av støy i
eget litteratursøk, ville ha hard empiri, tverrfaglig, om nefrokalsinose hos oppdrettsfisk:
faser, miljøfaktorer, regenerasjon etter sjøsetting, livsløp.

Full scoping, domenepresisering og «hvorfor akkurat disse valgene»:
plattformwikien, `prosjekt/idebank/28-nefrokalsinose-litteratursok` (opprinnelig scope) og
`prosjekt/idebank/29-forskningssok-rammeverk` (generaliseringen, denne omdøpingen, og
kildevalgene under).

```bash
python3 -m venv venv && venv/bin/pip install -r requirements.txt
venv/bin/python cli.py "nephrocalcinosis smolt seawater transfer" -n 10
venv/bin/python cli.py --lignende 10.1111/jfd.70099   # relasjonelt: nærmeste i cachen
venv/bin/python cli.py --gap 10.1111/jfd.70099        # citation-gap-testen, se under
venv/bin/python -m pytest -q
```

## Citation-gap-testen (`citation_gap.py`)

Aaron Tays fleksibilitets-probe (idébank #29): *«finn papirer som burde vært sitert av X,
men ikke er det.»* Spesialiserte forskningsverktøy (Elicit, Consensus, Undermind, AI2
Paperfinder) feilet denne testen systematisk i uavhengige tester — den skiller ekte
relasjonelt søk fra et pent rangert ekko av det som uansett siteres. `--gap ID` henter
papirets faktiske referanseliste (Europe PMC `/references`) og viser hvilke av `bank.py`s
semantiske naboer som IKKE står der — kandidater for menneskelig vurdering, ikke en dom
(samme ærlighets-prinsipp som resten av verktøyet).

✅ **Live-verifisert 2026-09-04** — men ikke slik det var planlagt. EBIs `/references`
svarte fortsatt 503 «temporarily unavailable due to maintenance» to dager etter at dette
ble kalt et vedlikeholdsvindu; det er ikke et vindu lenger, og OpenAlex-fallbacken er i
praksis den eneste armen som kjører. Gap-testen ble kjørt mot ekte data via den, og
fungerer: 6 cachede naboer, 5 gap, referanselisten parset korrekt.

### Kilde-union + dekningsforbehold (lagt til 2026-09-04)

Verifiseringen avslørte et problem verifiseringen selv var i ferd med å gå glipp av.
Fallbacken *fungerte* — men den var UFULLSTENDIG: for `10.1111/jfd.70099` kjente OpenAlex
13 referanser, mens Crossref (Wileys egen deposit) oppga 20. UI-et skrev «Papiret siterer
13 kilder selv» som et faktum.

Det er ikke en kosmetisk feil. **En for kort referanseliste gjør gap-testen systematisk
for snill mot seg selv:** hver referanse kilden ikke kjenner, blir en nabo som feilaktig
framstår som «ikke sitert» — et falskt gap. Nøyaktig den feilen proben er bygget for å
avsløre hos Elicit/Consensus/Undermind.

To grep, begge nødvendige:

1. **Union, ikke valg** (`adapters/crossref.py` + `citation_gap._forén`). En referanse
   kjent av én kilde er en referanse. Nøkkelen er DOI når den finnes, normalisert tittel
   ellers — samme to-trinns identitet som selve matchingen, så ingen telles dobbelt.
   Målt: 13 → 20, altså nøyaktig utgiverens eget tall, og de 5 gjenværende gapene holdt
   seg (funnene var ekte — nå også forsvarlige). Crossref er aldri alene nok, siden mange
   utgivere ikke deponerer referanselister offentlig, og feiler derfor stille: en manglende
   supplering velter aldri et svar primærkilden alt har levert.
2. **Dekningsforbehold** når listen fortsatt er kortere enn `reference-count` fra
   utgiverens egen deposit. Da står det i UI-et OG i den eksporterte rapporten hvor mange
   som mangler, og at listen derfor er *for lang, ikke for kort*. Verifisert live på
   `10.1016/j.aquaculture.2022.738104`: 63 av 72. Forbeholdet forsvinner når det ikke
   gjelder — et permanent «kan være ufullstendig» ville blitt lest som støy.

**Sidefunn verdt å merke:** Crossref-supplementet gjorde tre eksisterende gap-tester
nettverksavhengige uten at noe sa fra. De gikk grønt fordi maskinen tilfeldigvis hadde
internett, og `test_europe_pmc_svarer_normalt_bruker_ikke_openalex` sluttet i praksis å
verifisere det navnet lover. Lukket med en autouse-fixture som gjør at ingen test i fila
kan nå nettet uten å overstyre den eksplisitt.

## Arkitektur — de fire trinnene

| Trinn | Modul | Kilde |
|---|---|---|
| Resolve | `resolve.py` (kopi, uændret) — brukt KUN for eksakt-tittel-flagg, se under | `vertikal-sok-mal` |
| Aggreger | `adapters/europe_pmc.py` (påkrevd) + `adapters/core.py` (tilleggskilde, se under) — spørretid + 24t TTL-cache | Europe PMC (EU, EMBL-EBI) + CORE |
| Ranger | `ranking.py` — domene-nærhet-bånd + (ferskhet, siteringer) | `rank.py` (kopi, uendret) |
| Strukturer | `schemas.py:PaperDossier` | — |

**Pluss ett lag mer enn malen spesifiserer:** `bank.py` — sqlite-vec-cache av
abstract-embeddinger (bge-m3, husets delte embedder), for `--lignende`-søk. Dette er den
konkrete gjenbruken av husets kunnskapsbank-mønster (`bøker/fag_bank.py` +
`fag_sok.py`: embed → sqlite-vec → avstand-rangert søk) — **ikke** `bøker/hoster.py`
sin CC-lisens-gate, som løser et annet problem (permanent redistribuerbar korpus).
`bank.py` er en privat, TTL-ånds cache av API-metadata (abstract, ikke fulltekst) for
ett verktøys søk — samme juridiske klasse som ADR-004, ikke bok-banken.

### Embedder — lokalt vs. Dokploy (lagt til 2026-09-04)

`bank.py`s embedder er miljø-avhengig, ikke ett fast valg: **lokalt** (Anders' Mac)
brukes fortsatt husets delte bge-m3-embedder (`silverbullet/ops/semantisk_sok.py`) via
en `sys.path`-import — den kaller til slutt en Ollama-instans på `localhost`/hjemme-
flåtenoden, uoppnåelig fra en Dokploy-container på Netcup. **Sett `AI_PROXY_URL`**
(kun i Dokploy-miljøet) og `bank.py` bytter i stedet til `ai-proxy`s `/embed`
(mistral-embed, EU-direkte, nås på det interne Docker-nettverket `ai-intern`, som er
separat fra `dokploy-network`). `AI_PROXY_WIKI_ID` (default `"forskningssok"`)
brukes kun til kost-attribusjon i ai-proxy, ikke autentisering — nettverksisolasjon
(kun containere på `ai-intern` når endepunktet) ER auth-grensen.

**Begge er 1024-dim (ingen skjema-endring), men IKKE samme vektor-rom** — bge-m3 og
mistral-embed er målt ulike fordelinger. `cache.db` må derfor være embed-modell-REN:
ALDRI kopiere en lokal `cache.db` inn i prod-volumet (de er allerede strukturelt
atskilt — lokal fil er gitignored, prod starter tomt). Prod-deploy koster småbeløp i
ekte Mistral-API-bruk (mistral-embed er billig — se `ai-proxy/main.py`s prisliste),
ikke lenger gratis som lokal Ollama.

Klienten kontrollerer også modell-ID (`mistral-embed`), dimensjon (1024), antall vektorer
og lengden på hver vektor fra `/embed`. Avvik stopper bygging/søk før embeddingene brukes.
Proxyen gir modellaliaset, ikke en versjonsfestet provider-ID; et uvarslet bytte bak samme
alias kan derfor ikke oppdages av denne sjekken alene.

**Teste `AI_PROXY_URL`-gatede flater (dossier, embed) lokalt uten Dokploy-tilgang**
(lagt til 2026-09-16): Anders' Mac har ingen nettverkstilgang til den EKTE ai-proxyen —
den er bevisst nettverksisolert til `ai-intern` (`ai-proxy/docker-compose.yml`:
`internal: true` og `expose: ["8000"]`), ikke en Mac-begrensning. `silverbullet/ops/lokal_ai_proxy.py`
erstatter kontraktens FORM lokalt (`/complete` + `/embed`) og forwarder til lokal Ollama:
```bash
python3 ~/prosjekter/silverbullet/ops/lokal_ai_proxy.py 8421   # egen terminal
AI_PROXY_URL=http://127.0.0.1:8421 venv/bin/uvicorn api:app --port 8420
```
Verifisert ende-til-ende 2026-09-16: full 5-seksjons dossier-generering + embedding-
basert søk mot en ekte kjørende instans. Se scriptets egen docstring for kontrakt-detaljer.

### Deploy — Dockerfile + docker-compose.yml (lagt til 2026-09-04)

Samme mønster som `stromkontrol` (privat-pilot-app på Dokploy): `Dockerfile`
(`python:3.14-slim`, `uvicorn api:app`), `docker-compose.yml` (volum `/data`,
`dokploy-network: external`).

**Arbeidsdelingen mellom compose og Dokploy-UI, målt 2026-09-04:** denne linjen sa
«ingen Traefik-labels i fila» — det er FEIL, og har vært det siden middlewarene ble lagt
inn. `docker-compose.yml:46-49` definerer BÅDE `forskningssok-auth` (Basic Auth) og
`forskningssok-forwardauth`. Det er husets dokumenterte mønster
(`integrasjoner/dokploy` §Domains-fanens Middlewares-felt er en REFERANSE): middlewaren
defineres som label i appens egen compose, og Domains-fanen refererer bare NAVNET
(`forskningssok-auth@docker`). Limer man credentials rett inn i UI-feltet, forkaster
Traefik hele ruten.

**Ruting** derimot eier Dokploy: ingen router-labels finnes i noen av husets 12
compose-filer på `dokploy-network`, fordi Dokploy genererer dem selv fra Domains-fanen.
En håndskrevet router ville kjempet mot den genereringen. `.dockerignore` utelater `venv/`/`.git/`
(uten den kopierte `COPY . .` inn en hel Mac-kompilert venv og full git-historikk —
fanget under bygging, bildet gikk fra å dra med seg venv til en ren 72 MB).

**`paths.py`** samler `cache.db`-stien ETT sted (`FORSKNINGSSOK_DB`-env, default
uendret repo-rot-sti) — `bank.py` og alle tre `adapters/*.py` beregnet denne
uavhengig av hverandre før dette, en reell fare for en "halvveis persistert" cache
ved Dokploy-volum (noen treff overlever redeploy, andre forsvinner stille).

**Live-verifisert med ekte `docker build`/`docker run`, ikke bare lest kode:**
bygget for både `linux/arm64` (min Mac) og `linux/amd64` (Netcup-noden er AMD EPYC).
Kjørte containeren med et volum montert på `/data` og en mock ai-proxy-server på
verten (`host.docker.internal`) — et ekte søk mot Europe PMC/CORE returnerte 3
papirer, embeddet via mock-en (verifiserte `wiki_id="forskningssok"` i requesten),
cachet til det monterte volumet (37 papirer, 4.5 MB), og overlevde en `/api/status`-
sjekk etterpå. Full kjede fra container til ekte kilder til (mocket) embed til disk,
ikke bare «bildet bygger».

DNS er allerede satt (Anders, deSEC) — `forskningssok.lauvasdata.no` → `159.195.20.82`,
verifisert identisk med `stromkontrol.lauvasdata.no`.

**Live siden 2026-09-04.** Deployet, DNS + TLS + ruting verifisert med ekte
Let's Encrypt-sertifikat (`ops/autorisering_smoketest.py --dry-run` i lauvasdata:
9 ok, 0 feil). Ett reelt driftsfunn underveis: Domains-fanens innstillinger var
lagret i Dokploy-panelet men aldri skrevet til den kjørende containeren («lagret,
ikke deployet») — `docker inspect` viste kun Basic Auth-labelen, ingen
`traefik.http.routers.*` — løst med en eksplisitt redeploy.

### To tilgangsmiddlewares, kun én aktiv om gangen

`docker-compose.yml` definerer BEGGE, Dokploys Domains-fane refererer kun den ene:

- **`forskningssok-auth@docker`** (Basic Auth, delt statisk credential) — **fjernet
  2026-09-29**: ikke i bruk på noen rute, og hashen sto i dette offentlige repoet.
  Passordet regnes som brent. En ny reserve lages som fil-middleware på noden, aldri her.
- **`forskningssok-forwardauth@docker`** (ekte portal-SSO, lagt til 2026-09-04) —
  observert aktiv ved live-kontrollen 2026-09-24: uautorisert kall ga JSON
  `401 {"detail":"Ikke autentisert"}` uten `WWW-Authenticate: Basic`.
  Traefik spør `/api/auth/forward` FØR proxy, samme endepunkt ADR-042 bruker for
  wiki-instanser. Ingen credentials for en innlogget, grantet bruker. Krever en
  ekte portal-konto med `app_access="forskningssok"` — Ulvens Basic Auth-lenke
  slutter å virke for ham inntil invitasjonen hans faktisk er fullført.

  **En kjent felle traff oss live ved første bytte** (`konsepter/kjente-feller`
  §Auth/ForwardAuth, dokumentert allerede 2026-06-22): `address` MÅ peke internt
  på backend-containeren (`http://lauvasdata-portal-xaxnqv-backend-1:8000/...`),
  ALDRI på det offentlige `api.lauvasdata.no`. Peker den offentlig, ruter Traefik
  forespørselen gjennom seg selv på nytt, og det andre hoppet overskriver
  `X-Forwarded-Host` til `api.lauvasdata.no` — endepunktet finner da ingen app og
  svarer 403 «Ukjent app-host». Fikset til intern adresse, live-verifisert
  etterpå. **Restrisiko:** containernavnets Dokploy-suffiks (`xaxnqv`) kan endre
  seg ved en full gjenskaping av portal-appen — samme feil dukker opp igjen om
  det skjer, sjekk `docker ps | grep backend` på nytt da.

### Hvorfor `resolve.py` IKKE styrer hovedsøket

`resolve.py` sin kandidat-gren matcher på SUBSTRENG — riktig for et navn («Ola Hansen»),
feil for en emnesetning mot lange papirtitler («nephrocalcinosis smolt seawater
transfer» er verken substreng av eller inneholder noen ekte tittel). Europe PMCs egen
relevans-søk ER resolve-steget for oppdagelses-søk her. `resolve()` brukes derfor kun
til å oppdage det ene ekte tilfellet den passer: spørringen er ORDRETT en tittel
(Ulven limer inn en kjent tittel). Se kommentaren i `cli.py:sok_og_ranger`.

## Kildevalg — hvorfor Europe PMC, ikke arXiv

Vurdert eksplisitt (Anders spurte om husets arXiv-maskineri, `bøker/arxiv_harvest.py`
m.fl., kunne gjenbrukes som KILDE — ikke bare mønster):

- **Feil domene.** arXiv dekker math/cs/physics/q-bio — fiskeveterinær-patologi
  publiseres i `Journal of Fish Diseases`/`Aquaculture`/PubMed-indekserte tidsskrifter,
  ikke arXiv. Live-søk 2026-09-02 traff 0 relevante treff der.
- **Feil bruksklasse.** `bøker/hoster.py`/`oai_harvest.py` sin CC-BY/SA/CC0-gate løser
  «bygg en permanent, redistribuerbar bok-bank» — de fleste veterinær-tidsskrift-artikler
  er verken CC-lisensiert eller trenger å være det for et privat søkeverktøy. Husets EGEN
  målte tabell i `oai_harvest.py` (2026-08-23) viser **Europe PMCs OAI-endepunkt er dødt
  (404)**, og de fleste akademiske OAI-kilder gir 0 % CC-utbytte — CC-gaten ville
  strupt nesten alt reelt innhold i dette domenet.
- **Hva SOM overføres:** embed/chunk/sqlite-vec-mønsteret (`hoster.py`, `fag_bank.py`) og
  husets delte bge-m3-embedder (`silverbullet/ops/semantisk_sok.py:embed`) — se `bank.py`.

**Europe PMC (EU, EMBL-EBI)** er i stedet primærkilden: REST-søk, ingen nøkkel, og
`citedByCount` + `isOpenAccess` følger med i selve kjernesvaret — den planlagte
OpenAlex-siteringsberikelsen (spec'et som «andreklipp») er derfor IKKE bygget i v1, den
var overflødig. Live-verifisert 2026-09-02: `"nephrocalcinosis salmon"` → 201 treff,
inkl. Pharmaq Analytiq / Journal of Fish Diseases-funn direkte relevante for domenet.

## Tredje kilde — CORE (institusjonsarkiv/gråtekst)

`adapters/core.py` — institusjonelle open-access-repositorier (masteroppgaver, ph.d.-
avhandlinger), den klassen norsk gråtekst Europe PMC aldri indekserer. Slått sammen med
Europe PMC i selve søket (`cli.py:sok_og_ranger`, lagt til 2026-09-02 — adapteren var
bygget og live-verifisert en økt tidligere, men sto ubrukt inntil da). Europe PMC er
PÅKREVD kilde (feil der stanser søket); CORE er en TILLEGGSKILDE — en CORE-feil
degraderer synlig via `kilder`-feltet i `/api/sok`-responsen, tar aldri ned et ellers
fungerende søk. `dedup.py` fjerner dubletter på tvers av kildene (DOI FØRST, normalisert
tittel som fallback — samme funn kan finnes både Europe PMC-indeksert og som
institusjonsarkiv-kopi).

## Ranking — ADR-013s pending-prinsipp på et nytt korpus

Se `ranking.py`-docstringen. Kort: `arkitektur/adr-013-rangering-konfidens-ferskhet`s
«un-anriket ≠ verdiløst» blir her «et ferskt, lite-sitert papir ≠ et dårlig papir» —
domene-nærhet (norske fagmiljøer: Havforskningsinstituttet, Veterinærinstituttet, NMBU,
Nofima, Pharmaq + kjerne-fagtidsskrifter) rangeres FØR siteringstall, ellers ville et
2026-Havforskningsinstituttet-funn (0 sitater, for nytt) begravd seg selv under et
2015-MIT-funn (50 sitater) i et helt annet fagfelt.

**Tittel-dekning innenfor båndet (lagt til 2026-09-06, målt først).** `evaluer.py` på
profilens eget standardsøk viste at når alle topptreff havner i samme bånd, avgjorde
`(-år, -siteringer)` alene: to ferske 2026-papirer som bare NEVNTE søkeordet i abstractet
lå over seks eldre papirer med søkeordet i selve tittelen (dommeren: grad 1 mot grad 3).
Europe PMCs egen rekkefølge var like skjev, så kilderang kunne ikke brukes. `ranger()` tar
nå spørringen og sorterer innenfor båndet på `tittel_dekning` (andel søkeord i tittelen,
bøyningstolerant uten språkspesifikk stemmer) FØR ferskhet. Båndet er fortsatt øverste
dommer; ADR-013-prinsippet står (et ferskt papir taper aldri på siteringstall). Kallere
uten tekstspørring (Utforskning av et OpenAlex-emne) er uendret. Målt med samme dommer
(gpt-oss:20b, n=12) samme kveld: konkordans 0.79 → 0.91 på standardsøket. Forklart i
«Om»-panelet, fordi det er en regel brukeren kan lese, ikke en vekt.

**Species-trap-motvekt** (lagt til 2026-09-02, Svart hatt-funn): ren embedding-avstand har
ingen art-/domenefilter — et menneske-nyrestein-funn (delt nøkkelord «nephrocalcinosis»)
kan rangere høyt blant fiskefunn kun på tekstlig nærhet, observert live med et ekte
CYP24A1-funn. `arts_naer()` bånd papirer som nevner målarten (laks/oppdrettsfisk) over de
som ikke gjør det — FLAGGER, filtrerer aldri bort. Se `domeneprofil.py:arts_naer_tekst`.

Denne bandingen gjaldt opprinnelig kun hovedsøket (`ranking.py:ranger`) — `bank.py`s
relasjonelle paneler (`--lignende`, «Lignende»-fanen, citation-gap, og FDR-038s ambient
Relevans-panel i Skriv-modus) viste samme `arts_naer`-flagg, men i ren avstand-rekkefølge,
så et artsfjernt treff kunne likevel ligge ØVERST med bare et advarselsikon ved siden av
(idébank #30s navngitte gap). Lukket 2026-09-02 (natt): `bank.py:_naboer_fra_rader()`
bånder nå (domene_naer, arts_naer, avstand) i alle fire paneler, samme prinsipp som
hovedsøket — ingen kandidat fjernes, kun rekkefølgen endres. Frontend viser et ★ (samme
symbol som hovedsøkets resultatliste) for domene_naer, slik at omordningen er synlig,
ikke en stille overraskelse mot avstand-tallet ved siden av. Live-verifisert mot ekte
cachede papirer i kjørende app (chrome-devtools): et CORE-treff med lavere avstand enn et
Journal of Fish Diseases-treff ble korrekt vist ETTER det domene-nære treffet.

## Ikke gjort (bevisst, v1)

- **Ekte evidensnivå-KLASSIFISERING** (en rangeringsakse: systematisk oversikt > studie >
  case-rapport) — krever NLP over fulltekst, ikke bygget. Det som FINNES (lagt til
  2026-09-02): `evidensniva.py` — et mønster-badge for visning (signalord forfattere selv
  bruker: «systematic review», «case report» …), aldri brukt til å filtrere/rangere. Se
  modulens egen docstring for hvorfor det IKKE er det samme som ekte klassifisering.
- **DisCoCat-typet sitasjonsgraf** (typede morfismer: støtter/motsier/bygger-på) —
  eksplisitt utsatt, samme datamangel-felle (få eksempler mot 1024 dim) som
  `konsepter/discocat-operator` selv fant på wiki-grafen. `bank.py` er ren
  distribusjonell likhet, første søyle, ikke tredje.
- **Betalte kilder** (Web of Science, Scopus) — først når firmaet faktisk bestiller.
- **Fulltekst-mining** — kun abstract, med mindre papiret er open access eller brukeren har
  lastet opp PDF-en selv (se §Egne PDF-er).
- **Integrasjon mot firmaets ultralyd-skanndata** — eget, mye større prosjekt.

## Lisens/tilgang — hvorfor ikke «koble til bruktsøk»

Opprinnelig idé (idébank #28): koble til `bruktsøk`/`bruktmarked` for pris/lisens på
litteratur Ulven vil kjøpe. Undersøkt 2026-09-02: bruktmarked er ISBN-baserte fysiske
varer (Speider/FDR-029: Open Library-oppslag → Bokbörsen/Aurelia-priser) — journalartikler
har DOI, ikke ISBN, og omsettes ikke der. Strukturelt feil domene, ikke koblet til.

Det som faktisk finnes: `adapters/openalex.py:tilgang()` leser lisens/fri-PDF/utgiver fra
DET SAMME OpenAlex-kallet `konsepter()` allerede gjør (ingen ekstra HTTP) — ekte
SPDX-aktig lisensstreng (f.eks. `cc-by-nc-nd`), direkte fri-PDF-lenke når den finnes,
utgivernavn, og oa_status. **Ingen prisdata finnes noe sted i OpenAlex** — `/api/tilgang`
returnerer ærlig fravær (aldri en gjettet pris), med en `doi.org`-lenke til utgiveren når
ingen åpen kopi er funnet.

## «Om»-panelet — metodikk/transparens i selve UI-et (lagt til 2026-09-04)

Gul/svart hatt-gjennomgang med Ulven som bruker fant ett konkret gap: alt over (kilder,
hva verktøyet aldri gjør, domeneprofilen) sto kun i denne README-en — en bruker som
eksplisitt krever «hard empiri» møter et black-box-inntrykk i UI-et selv om rangeringen
faktisk er lesbar Python. `frontend/index.html` fikk en «ℹ️ Om»-knapp i toppbaren som
åpner et modalvindu med samme innhold destillert: kilde-nåbarhet (live, via `/api/status`
— nå med CORE lagt til der, ikke bare Europe PMC/OpenAlex), hva som ALDRI gjøres (ingen
syntese, ingen fulltekst-mining, flagger/omordner men filtrerer aldri), domeneprofilen
eksplisitt, og hvor dataen faktisk lever (lokal sqlite, ingen deling ennå).

**Ekte rendrings-bug fanget og fikset under bygging** (chrome-devtools, ikke antatt
riktig): modalens `hidden`-attributt ble overstyrt av `.om-overlay{ display:flex }` —
klasse-selektoren og UA-stilarkets `[hidden]`-regel har lik spesifisitet, og siden
forfatterstilen kommer sist i kaskaden vant `display:flex` uansett attributt. Fikset med
en eksplisitt `.om-overlay[hidden]{ display:none }`-regel (høyere spesifisitet).
Live-verifisert: skjult ved last, åpner med kilde-status synlig, lukkes med
Escape/bakgrunnsklikk/×-knapp.

## Ett arbeidsrom med skuff — modusbryteren er borte (2026-09-04)

> **Status 2026-09-06, les dette før resten av avsnittet.** Dokumentskuffen beskrevet
> under ble samme kveld (09-04, senere) erstattet av **sitatbanken**: skuffen viser i dag
> sitatene dine gruppert på papir, med relasjonelle naboer og eksport, og har INGEN
> redigerbar brødtekst (`contenteditable` finnes ikke i `frontend/index.html`). «Nå»-laget
> i varme-panelet følger derfor sitatene, ikke en utkasttekst. Utkast-endepunktene
> (`/api/utkast`, `/api/omfang`, `/api/rapport/omfang`, `/api/rapport/dokument`) og
> `scoping.py` ligger igjen i backend uten én eneste kaller fra flaten, bygget for
> skriveflaten i idébank #30, ikke fjernet. Om de skal få en flate igjen eller
> pensjoneres er en åpen beslutning (`prosjekt/forskningssok-veikart` fase 1, punkt 1);
> fram til den er tatt beskriver resten av dette avsnittet HISTORIEN, ikke flaten.

Fram til nå var «Les» og «Skriv» to modi bak en bryter i toppbaren, og et sitat kunne
bare havne i en notatliste. Anders' brief var at flaten «ikke er så oversiktlig»: søk og
treff til venstre, lesevindu i midten, en dokumentbehandler som **kommer opp under** når
man siterer og kan trekkes opp og redigeres direkte i, og relevans til høyre som blir
varmere over tid.

Skallet er derfor nå ETT: tre paneler over en skuff. Skuffen er kollapset til en
44px-linje til du trenger den, spretter opp av seg selv når du siterer, og dras til
ønsket høyde i grepet på toppkanten. Poenget med at den ligger under og ikke bak en
bryter: et sitat kan lande i dokumentet uten at du forlater papiret du leser.

### Sitat ↔ dokument: ett lager, valgfritt medlemskap

Hybriden Anders valgte framfor både «alt inn i dokumentet» og «dokumentet er opt-in».
`sitater.utkast_id` er nullbar:

- Er et dokument åpent når du siterer, festes sitatet til det med én gang.
- Er det ikke det, blir sitatet **løst** — synlig i skuffens «Løse»-linse, festbart senere.
- «Løsne» setter kolonnen tilbake til NULL. `slett_sitat` er den ENESTE veien til faktisk
  tap, og må velges eksplisitt. Å slette et dokument etterlater sitatene, ikke sletter dem.

De tre linsene i skuffen (I dokumentet / Løse / Alle) er tre spørringer mot samme rad —
ingen av dem kopierer noe, et sitat har én identitet uansett hvilken linse du ser det
gjennom.

### Varme — to lag, synlig adskilt

«Relevansen blir varmere og varmere» er implementert som to lag som slås sammen i ett
panel men aldri blandes til ett tall, fordi de to er ulike slags påstander:

| Lag | Kilde | Hukommelse | Skala i UI |
|---|---|---|---|
| **varig** | `bank.varme` — akkumulert av det du gjør | overlever dokumentbytte og omstart | relativ (mot listas maks) |
| **nå** | `bank.lignende_tekst` mot dokumentteksten | glemmer alt ved dokumentbytte | absolutt (`1 - avstand/2`) |

Vekter: sitert 6, festet til dokument 4, åpnet 1. Sitering (og festing) sprer 30 % av sin
egen vekt til papirets fem nærmeste semantiske naboer — det er grunnen til at panelet kan
løfte fram noe du **aldri har åpnet**: ukjent, men i selskap med noe du brukte. Åpning
sprer ikke, og telles én gang per papir per økt; ellers hadde panelet målt navigasjon i
stedet for interesse. Ingen forfall: varmen synker aldri av seg selv, et ubrukt papir blir
kaldt relativt, ikke absolutt.

Kortet navngis av den **sterkeste** handlingen, ikke den siste (`HENDELSE_RANG`).

**Tre ekte feil fanget live under bygging** (chrome-devtools mot ekte cache, ikke antatt
riktig) — alle tre var tilfeller av at flaten sa noe annet enn dataen:

1. *«nå»-laget var maks-normalisert.* Tolv kandidater lå på avstand 0.955–1.002 — ~5 %
   spredning — og normaliseringen tegnet dem ALLE som nesten fulle stolper. Panelet
   påstod «alt er brennhett» der sannheten var «alt ligger middels nær, og omtrent like
   nær». Byttet til absolutt skala: en flat gruppe ser nå flat ut.
2. *Fargerampen gikk gjennom grått.* Rett RGB-lerp kald→varm treffer rgb(175,152,140) på
   midten, en avmettet grå som forsvant mot `--surface` — altså nettopp de halvfulle
   stolpene, som er de vanligste. HSL-interpolasjon løste det ikke: endepunktene ligger
   ~180° fra hverandre, «korteste vei» er tvetydig, og implementasjonen valgte veien om
   magenta. Løst med et eksplisitt mellomstopp (`--lunken`) og to korte RGB-segmenter.
3. *Kortet sa «du har lest det» om et papir jeg nettopp hadde sitert* — `siste_hendelse`
   ble overskrevet av en sidelasts «apnet». Derav `sterkeste_hendelse`.

### Lagring og deling

Skuffen eksporterer dokumentet slik det står — brødteksten din **pluss** sitatene festet
til det, med full kildehenvisning — via `/api/rapport/dokument` (`rapport.dokument_blokker`,
den femte malen). Markdown og PDF fra samme Blokk-liste som resten, «Kopier» legger
Markdown på utklippstavlen, «Del» sender PDF-en til systemets egen delingsmeny
(`navigator.share`) med nedlasting som fallback. Verktøyet laster ingenting opp noe sted
— deling er at DU sender filen.

Dette er den eneste malen som blander egen prosa med sitert kildetekst, og skillet er
derfor bygget inn i blokk-typene (`p` mot `sitat` + kildelinje): en delt PDF må aldri
kunne leses som om du selv skrev det du siterte.

### To feil i skuffen, funnet etter at den var «ferdig» (2026-09-04)

- **Slettedialogen løy.** «Sitatene du har lagret blir liggende som løse» — men
  `slett_utkast` rørte ikke `sitater`, så `utkast_id` pekte på en rad som ikke fantes.
  Sitatet forsvant dermed fra BEGGE arbeidslinsene: «Løse» spør på `IS NULL`, «I
  dokumentet» på en id ingen kan velge. Synlig bare under «Alle». Løsningen skjer nå i
  `bank.slett_utkast`, der invarianten hører hjemme — ikke ved at frontend husker å rydde.
- **Sitat-telleren i toppbaren frøs** så snart du byttet til «Løse»-linsen, fordi den ble
  satt som en bivirkning av «I dokumentet»-linsens henting. Nå har den sin egen.

Og én ytelsessak: «nå»-laget koster en full embedding av utkastteksten (bge-m3 lokalt,
ai-proxy i Dokploy). Autolagringen fyrer også når bare tittelen endret seg, så den ber nå
om varme med `{tvungen: false}` og hopper over hentingen når teksten er uendret. Alt annet
(sitering, festing, fanebytte) endrer det VARIGE laget og må tvinge en henting.

## Domeneprofilen som datafil (2026-09-04)

```bash
# standard — uendret oppførsel for Ulven-instansen
venv/bin/uvicorn api:app --port 8420

# et annet fagfelt: navn i profiler/, eller absolutt sti til en .toml utenfor repoet
FORSKNINGSSOK_PROFIL=/sti/til/mitt-fagfelt.toml venv/bin/uvicorn api:app --port 8420
```

Profilen eier fagmiljøer, fagtidsskrifter, målobjekt-termer, homonym-kollisjoner,
forskningsakser — **og UI-tekstene**. Det siste er poenget: verdiene ble samlet i
`domeneprofil.py` alt 2026-09-02, men ni steder i `frontend/index.html` sa fortsatt «laks»
rett ut, og `rapport.py` skrev det inn i eksporterte PDF-er. Det er de stedene et
profilbytte garantert ville glemt — og de ville ikke feilet, bare påstått feil fagfelt.
Flaten leser dem nå fra `/api/profil`.

**Bevist, ikke påstått.** `tests/test_domeneprofil_generisk.py` laster
`tests/fixtures/annetfagfelt.toml` — bygningsakustikk, valgt fordi det deler null vokabular
med lakseoppdrett — og sjekker at fiske-oppførselen faktisk FORSVINNER: et laksepapir er
ikke lenger domene-nært, aksenavnene skifter, båndingen snur rekkefølgen, og merketeksten i
en eksportert rapport følger med. Å lese koden og ikke se ordet «laks» beviser ingenting om
hva den gjør.

Én av testene er en detektor (`test_ingen_python_modul_navngir_fagfeltet_i_kjorende_kode`):
den parser AST-en til hver modul og feller fagfelt-ord i strengliteraler, men lar
docstrings og kommentarer stå — de er institusjonell hukommelse om HVORFOR en mekanisme
finnes, og skal nevne det konkrete tilfellet den ble bygget for. **Positiv kontroll kjørt:**
en plantet literal i `scoping.py` ble felt med fil og linjenummer, og detektoren gikk grønt
igjen da den ble fjernet. Tolv grønne tester på første kjøring er ellers nettopp når en
detektor skal mistenkes for ikke å måle noe.

Verifisert live side ved side: to instanser, samme kode, ulik profil — `★ / ⚠ art? /
«nephrocalcinosis salmon»` mot `◆ / ⚠ rom? / «reverberation time classroom»`, med akser,
«Om»-panel og søke-eksempel byttet i takt.

⚠ **Det finnes ingen andre ekte profiler enn fiskehelse.** Akustikkprofilen er en
testfixtur, ikke et fagfelt noen bruker. Mekanismen er verifisert; at et VILKÅRLIG fagfelt
gir gode treff er ikke — kildene (Europe PMC, CORE) er biomedisinsk tunge, og et fagfelt
utenfor den dekningen vil merke det uansett hvor generisk profil-laget er.

## Verifiser påstand mot web-kilder (FDR-028, gjenbrukt) (2026-09-05)

Ulven krever hard empiri. Verktøyet viser ellers KUN rå litteratur, aldri en LLM-parafrase.
Denne funksjonen er det ENESTE unntaket, og den er bevisst bygget som et strengt avgrenset,
tydelig merket lag ved siden av søket, aldri blandet inn i det rå treffet.

Marker en setning i leseflaten, trykk «Verifiser». Påstanden går til `ai-proxy` sitt
`/research`-endepunkt (FDR-028): EU-direkte Mistral med web_search, budsjettsporet per
`wiki_id`, ingen US-transit-fallback. Ikke oppfunnet her, portalen kaller det alt fra
`note_verify.py`. Vi arver mønsteret og gjenbruker samme `AI_PROXY_URL` som embeddingen.

**Den bærende disiplinen, arvet ordrett fra FDR-028: et verdikt UTEN kilder er uverifisert,
ikke et falskt grønt flagg.** Mistral svarer noen ganger fra egen trening uten å faktisk
kalle web_search, og da er kildelista tom. Flaten viser det da som «Uverifisert, modellen
hentet ingen kilder» i gult, aldri som en bekreftelse. `verifisert` i svaret er `bool(kilder)`,
aldri noe modellen selv sier. Verdikt-kortet bærer et «LLM-syntese mot web-kilder, ikke rå
litteratur»-merke øverst, og kildene vises alltid med lenke.

Kun tilgjengelig i Dokploy (der `AI_PROXY_URL` er satt), samme bryter som embeddingen.
Lokalt er knappen skjult framfor å feile ved klikk. ai-proxy rate-limiterer selv til 5/min
per wiki_id, som flaten forplanter lesbart.

**Live-verifisert i nettleser mot en lokal mock-ai-proxy** (ikke ekte penger): begge
tilstander, verifisert-med-kilder OG uverifisert-uten-kilder, med riktig merking og
Escape/bakgrunn/x-lukking. Enhetstestene mocker `/research` (suiten er nettverksfri).
Live ende-til-ende mot den deployerte ai-proxy gjenstår som Anders' hånd: verken den interne
`ai-intern`-adressen eller en betalende Mistral-nøkkel er nåbar fra Mac-en (målt: 402).

## Versjon — to tall, fordi de svarer på to ulike spørsmål (2026-09-05)

`v1.0.0` i toppbaren, og Anders' tagline i masthead-en ved siden av fagfeltet:

**«Vi er alle en versjon fram til vi dør.»**

Den sto først i leseflatens hviletilstand — riktig sted i teorien, og en måling viste at
det er praktisk talt uoppnåelig: profilens `sok_standard` kjører et søk ved last, så et
papir er alltid alt åpent. En personlig linje ingen ser er ikke en personlig linje.
Masthead-en er alltid synlig; linja skjules under 1100px, der de funksjonelle elementene
trenger plassen.

`VERSJON` er semantisk og settes for hånd — den sier hva utgaven BETYR, og er det Anders
og Ulven snakker om. `BYGG` er en hash over kildefilene, beregnet ved import, og sier
hvilken KODE som faktisk kjører. Det er det en feilrapport trenger.

**En versjon som bare er semantisk, lyver:** ingen husker å bumpe den, og «v1.0.0» sitter
da på tjue ulike utgaver. Et tall ingen KAN glemme å oppdatere er det eneste som holder.

Hvorfor ikke git-sha, som var det åpenbare: `.dockerignore` ekskluderer `.git/`, så et
`git rev-parse` i containeren har ingenting å lese. Det ville gitt tom streng i
PRODUKSJON og riktig svar lokalt — verste kombinasjon, siden feilen først viser seg der
den betyr noe. En build-ARG ville fungert, men krever at hver deploy husker å sende den.
Innholdshashen krever ingen av delene og er sann i begge miljøer.

To utelatelser som begge er testdekket, fordi de er det tallet betyr:

- **`versjon.py` teller ikke med i sin egen hash.** Ellers ville en ren `VERSJON`-bump
  endret byggnummeret uten at én kjørende linje ble annerledes.
- **`tests/` teller ikke med.** De er ikke i imaget, så samme kjørende kode ville fått
  ulikt byggnummer lokalt og i prod — nøyaktig forvirringen tallet skal fjerne.

Filnavnet hashes sammen med innholdet: en fil som bytter navn uten innholdsendring er en
annen utgave, og uten navnet ville de to hashet likt.

`/health`-detaljen bærer `version`/`releaseId` **bak X-Internal-Key**. Det offentlige
svaret sier fortsatt kun `status`, og en egen test låser at versjonen ikke lekker dit.

⚠ **Husstandarden fantes, og jeg sjekket den ikke først.** `konsepter/helsesjekk`
§Responsformat har spesifisert begge feltene siden 2026-06-15 — og målt 09-05 sender
INGEN app i huset dem. forskningssok er første implementasjon, fire måneder etter at
feltet ble skrevet. Nøyaktig samme felle som helse-endepunktet selv gikk i
(`reimplementer-i-stedet-for-gjenbruk`), i et repo som alt dokumenterer den.

Rettet: semantikken er standardens, ikke vår. `version` er tjenestens **publike/major**-
versjon — API-kontrakten en klient forholder seg til — og `releaseId` identifiserer den
**eksakte** utgaven:

| felt | verdi | hvorfor |
|---|---|---|
| `version` | `1` | full semver her ville gjort en bakoverkompatibel patch til en synlig kontraktendring for enhver som leser feltet slik standarden definerer det |
| `releaseId` | `1.0.0+<bygg>` | produktversjon **og** byggnummer — peker på én kode, ikke en klasse av dem |

Produktversjonen selv (`1.0.0`) bor i `/api/versjon`, som er flatens felt.

**Det som fortsatt IKKE er en husstandard:** hvordan en versjon utledes. Det finnes ingen
delt modul, intet skjema, og de eneste andre versjonsstrengene i huset er to ubrukte
`0.1.0` i package.json-filer. `versjon.py` er en løsning for dette repoet, ikke en
kanonisering — se README-avsnittet over for avveiningen.

## Citation-gap-testen kjørt live — proben overdrev med mer enn det dobbelte (2026-09-05)

Første ekte kjøring mot cachen, ikke bare mot mocks. `10.1111/jfd.13815` (2023) meldte
**8 av 10 naboer som gap**. Fem av dem er publisert 2024-2026.

Et papir fra 2023 kan ikke sitere et papir fra 2026. De fem var aritmetisk umulige å
sitere, ikke noe forfatteren overså — og proben talte dem som funn. **Ekte gap: tre.**

`gap_kandidater()` tar nå `kilde_aar` og deler svaret i to: `gap` (kunne vært sitert) og
`publisert_etter`. De ferske kastes ikke — huset flagger, det filtrerer ikke — men de
telles aldri som noe forfatteren gikk glipp av. Ukjent år på én av sidene gir ingen dom:
naboen blir stående som kandidat, fordi «vi vet ikke når den kom ut» ikke er det samme
som «den kunne ikke vært sitert».

⚠ **En nesten-feil fanget i samme endring:** gap-rapporten utledet «allerede sitert» som
«alt som ikke er i gap». De fem flyttede ville da stått under overskriften *«Allerede
sitert av kildepapiret»* — en stille feilklassifisering innført av selve fiksen. Egen
regresjonstest.

**Og EBI er fortsatt nede.** `/references` svarer 503 på tredje døgnet (målt 09-05, nede
siden 09-02). Hele svaret kom fra OpenAlex-fallbacken + Crossref-supplementet — men
CLI-en skrev aldri ut `referanse_kilde`, så utskriften røpet det ikke. Modulen har
rapportert kilden siden den ble bygget; transparens-prinsippet gjaldt returverdien og
ikke flaten noen faktisk leser. Nå skrives både kilde og dekningsforbehold ut.

**Ubekreftet, uendret:** Europe PMC sin egen `/references`-parsing har fortsatt aldri
kjørt mot ekte feltnavn. Den ventingen er nå tre døgn gammel.

## Sti — Literature Connector, semantisk (2026-09-05)

Kjeden som binder to vilkårlige papirer sammen (`sti.py`, «Sti»-fanen). Mønsteret er
Inciteful sitt, og **forskjellen må sies rett ut: deres sti går langs SITERINGER, vår går
langs BETYDNING.** Inciteful svarer «A siterte B som siterte C»; vi svarer «A ligner B som
ligner C». De besvarer ulike spørsmål — en siteringssti er en påstand om hva forfatterne
faktisk leste. Å kalle vår en siteringssti ville lånt en autoritet den ikke har.

Vi kan ikke bygge siteringsvarianten på dagens data uansett: referanselister hentes
on-demand per papir, aldri lagret som graf. Ærlig grense, ikke en skjult mangel.

Dijkstra med embedding-avstand som kantvekt — ikke bredde-først. To hopp på 0.95 er en
svakere kjede enn tre på 0.3, og styrken er det som skal vurderes. Hvert ledd viser sin
egen avstand, fordi en totalsum skjuler om kjeden er jevn eller har ett svakt ledd.

**`band=False` er ikke en detalj.** `lignende()` bånd-sorterer FØR den kutter til k, så
den kan skyve den aller nærmeste naboen ut av settet når den er bånd-svak. For et menneske
som leser en liste er det riktig; for en graf-traversering er det en forvrengt kantmengde.
Presentasjon og topologi er to ulike spørsmål, og `sti.py` ber om topologien.

Live mot de 55 cachede papirene:

    fiskenyre → lakseøkonomi Japan   5 hopp, 3.94
      nefrokalsinose (2023) → CO2/vekst (2018) → RAS-teknikk (2024)
      → laksebiometri (2009) → prisvolatilitet → lakseøkonomi (2005)

    fiskenyre → italiensk litteraturteori   ingen sti innenfor k=6

Den andre er like viktig som den første: **«ingen sti ved k=6» er ikke «papirene er
urelaterte»**, og svaret sier hvilken k som ble brukt i stedet for å konkludere. Tre
distinkte tomme svar holdes fra hverandre — ikke cachet, ingen vektor (papiret manglet
abstract, altså en isolert node), og genuint uoppnåelig — fordi de krever ulike handlinger.

## Revisjonsspor per søk (2026-09-05)

Idébank #29 §Kritikk C/D: fagmiljøet ber eksplisitt om dokumentasjon av hvert
filtreringslag PER spørring. «Om»-panelet svarte på metodikken generelt; ingenting svarte
på hva som skjedde i DETTE søket.

«20 kandidater» kan bety fire ulike ting. Revisjonen skiller dem: treff per kilde, om
CORE var nede, hvor mange dubletter som ble slått sammen, om Europe PMC svarte fra cache
(og hvor gammel den var) eller med et ekte kall, hvor mange som ble båndet foran, profil
og tid. Knappen «revisjon» ved trefftallet åpner den; sporet skal finnes, ikke ta plass
ufordret.

**Cache-alderen leses FØR søket.** Etterpå har `sok()` allerede skrevet en fersk rad, og
svaret ville blitt «0 sekunder» for hvert eneste søk — et tall som alltid ser likt ut
måler ingenting. Egen test låser rekkefølgen.

Sporet persisteres (`sok_logg`) og vises i «Om» → Søkehistorikk, fordi
reproduserbarhetskravet er at spørringene kan dokumenteres i ETTERTID, ikke bare mens
fanen står åpen. Loggingen kan aldri velte selve søket: et revisjonsspor som feller
søket ville vært en verre feil enn det manglende sporet det skulle forhindre.

⚠ **Kontraktendring:** `sok_og_ranger()` returnerer nå revisjonen som tredje verdi. Den
gamle `kilder`-dicten ligger uendret under nøkkelen `kilder`.

## Egne PDF-er — fulltekst for papirene som ikke er open access (2026-09-05)

Nesten alle Europe PMC-treff i dette korpuset er `isOpenAccess: N`. For dem hadde
leseflaten bare abstractet, og en forsker som FAKTISK har papiret gjennom
institusjonstilgang hadde ingen vei inn. Det var det største gjenstående produkt-gapet.

Dra en PDF inn i leseflaten (eller bruk filvelgeren). `dokumenter.py` trekker ut teksten
med pypdf, og fulltekst rendres som vanlige avsnitt i leseflaten — der utvalgs-
verktøylinjen alt bor, så «Sitér» virker på den uten en linje ny siteringskode.

**Den ene beslutningen som gjør resten gratis:** en dratt-inn PDF blir en **ekte rad i
`papers`**, ikke en sidevogn. «Lignende», ambient relevans, banding, varme, sitatbanken og
alle fire rapportmalene ser den fra første sekund uten å vite at den finnes.

**Identiteten er DOI-en inne i dokumentet, ikke filnavnet** (`Downloads (3).pdf` sier
ingenting). Fire veier, i prioritert rekkefølge:

| situasjon | resultat |
|---|---|
| du har et papir åpent | fila festes der — ditt valg slår DOI-en i fila |
| DOI på forsiden, papiret alt cachet | fulltekst fester seg på den raden, ingen dublett |
| DOI på forsiden, ikke cachet | DOI-en slås opp hos kilden, ekte metadata inn |
| ingen DOI | `lokal:<sha256>`, merket `kilde_kode=LOKAL`, tomt abstract |

DOI-en leses kun fra de **tre første sidene**. En DOI i referanselista på side 12 er en
ANNEN artikkels DOI, og å plukke den ville festet fulltekst på feil papir — den verste
feilen modulen kan gjøre. Egen test bygger et 6-siders dokument for å felle nettopp det.

**Tre ærlige grenser, sagt høyt i stedet for å oppdages senere:**

1. **Ingen OCR.** En skannet PDF har intet tekstlag. Fila lagres og kan åpnes, men flaten
   sier eksplisitt «ingen tekst kunne hentes ut» — et stille tomt panel ville sett
   nøyaktig ut som et papir uten innhold.
2. **Et lokalt papir får ALDRI et oppdiktet abstract.** Fulltekstens første avsnitt ville
   vært fristende, og er nøyaktig plassholder-som-verdi-fella §Metadata-gapet dokumenterer.
3. **Dokument-identitet er sha256 av BYTENE.** Samme fil to ganger er ett dokument; to
   ULIKE eksporter av samme artikkel er to. Å hashe den uttrukne teksten ville løst det
   og samtidig kollapset hver eneste skannede PDF til samme id — byte-identitet er den
   trygge av de to.

Sletting fjerner fila, men **beholder sitatene**: et sitat Ulven har kommentert er hans
arbeid, ikke en avledning av fila.

PDF-ene bor i `vedlegg/` ved siden av `cache.db` — altså i Dokploy-volumet, uten en andre
volum-beslutning — aldri som blobs i sqlite, og `vedlegg/` er gitignorert.

Live-verifisert i nettleser mot den ekte cachen, ikke bare enhetstestet: opplasting av
PDF-en til `10.1111/jfd.70099` (ikke-OA) → fulltekst i leseflaten → markert en setning →
«Sitér» → sitatet i banken med korrekt forfatter/DOI → overlevde reload → sletting av
vedlegget lot sitatet stå. En skannet PDF ga den ærlige meldingen. Null konsollfeil.
Fanget underveis: «1 sider».

## Dokumentet er tilbake: TipTap i skuffen (2026-09-07, gren `dokument-tiptap`)

Fase 2 i plattformwikiens `prosjekt/rapportmotor-veikart`, og utfall A på utkast-loven fra
`prosjekt/forskningssok-veikart`: utkast-endepunktene har en kaller igjen. Skuffen har to
linser, **Sitatbank** (alt du har sitert) og **Dokument** (det du skriver).

- **Editoren er TipTap på ProseMirror**, vendoret som ett IIFE-bundle i `frontend/vendor/
  tiptap.js` (bygget av `frontend/vendor/src/build.sh` med esbuild; kjøres kun ved
  oppgradering, aldri i CI eller imaget). Ingen CDN: dette er en privat flate bak auth.
  Lisenser MIT (tiptap, tiptap-markdown, prosemirror).
- **Et sitat er en egen node i teksten**, ikke en markering. Den bærer sitat-id, papir,
  tekst og kildelinje; klikk åpner papiret. «Sett inn» i sitatbanken legger det der
  markøren står, og Sitér i leseflaten gjør det samme når dokumentet er åpent. Fra
  sitatbanken kan kortet også dras til Dokument-fanen; skuffen åpnes, et dokument
  opprettes hvis nødvendig, og samme sitat-node settes inn og autolagres.
- **Lagring er Markdown med `[@sitat:ID]`** i `utkast.innhold`, autolagret 1,2 s etter siste
  tastetrykk. Ved åpning byttes markøren til en `<sitat-ref>` med tekst og kilde fra banken
  FØR markdown-parseren, så noden kommer tilbake hel. Et sitat som er slettet fra banken
  vises som «finnes ikke lenger», aldri som tom tekst.
- **Rapporten rendrer sitatet på stedet.** `rapport.dokument_blokker` deler avsnittet ved
  markøren og setter sitatblokk pluss kildelinje der det sto; sitater som er festet til
  dokumentet men ikke plassert i teksten, samles under «Kilder sitert» som før. Markdown og
  PDF fra samme Blokk-liste, PDF gjennom Typst. `# ` og `## ` i teksten blir underoverskrifter.
- **Varmens «nå»-lag følger dokumentet** når linsen er åpen, sitatbanken ellers.

Live-verifisert i Chrome mot ekte cache: nytt dokument, tittel, tekst, «Sett inn» fra
banken, autolagring, reload med noden intakt (id, papir, kildelinje), Sitér-mens-åpent,
PDF og Markdown lest tilbake med sitatet mellom de to setningene det sto mellom.

**Ikke bygget, sagt høyt:** fet/kursiv i PDF (markdown-lite, fase 5), deling av dokumenter
(ren enkeltbruker).

## PDF-motor: Typst bak Blokk-modellen (2026-09-06, gren `rapportmotor-typst`)

Første steg i husstandarden for rapportgenerering (plattformwiki
`prosesser/husstandard-rapportgenerering`): `til_pdf_bytes()` rendrer ikke lenger med
reportlab Platypus, men genererer Typst-kilde (`til_typst()`) og kompilerer den med
`typst`-pakken. Blokk-modellen og alle seks malene er uendret; kun det siste leddet byttet.

- **Malen er én fil, `rapport_mal.typ`,** og det eneste stedet merkevare og typografi bor for
  PDF. Fjordstein-tokenene (aksent, dempet, strek) står der som konstanter, ikke i Python.
- **Innhold sendes som strenger, aldri markup.** `_typst_streng` escaper bare backslash og
  anførselstegn; `#`, `*`, `$` og `<` i en tittel rendres bokstavelig. Testdekket ved å lese
  PDF-en tilbake med pypdf, ikke bare sjekke `%PDF`.
- **Fonten følger binæren.** Libertinus Serif er innebygd i typst, så `python:3.14-slim`
  gir samme resultat som Mac-en. Verifisert med `docker build` og kompilering inne i
  containeren samme kveld.
- **Målt fra baseline:** renderer-byttet tok fra 23:06 til commit, se git. Sammenlignbar
  leveranse 09-02 (Blokk-modell pluss PDF) tok 77 minutter.

Neste ledd i standarden er å løfte `rapport_mal.typ` og emitteren ut som felles motor når
stromkontrol migrerer; til da bor de her, bygget for å kunne løftes.

## Bok-banken som BAKGRUNN i syntesen (2026-09-25)

`syntese_fortelling.py` kan legge nærmeste chunks fra husets bok-bank (`bøker/boker.db`) til
som eget merket BAKGRUNN-lag ved siden av de cachede papirene. Bankposter siteres som
`[#bank:<chunk_id>]` og går gjennom samme `verifiser_kilder()`-gate; en artsnær post får
DIREKTE_KANDIDAT, resten BANK_BAKGRUNN (kan ikke støtte påstander om målobjektet alene).
Kildeblokken i utdata viser `[bok-bank, avstand ...]`, og `[BANK-BAKGRUNN: ...]` sier alltid
om banken ble brukt og hvorfor ikke.

To veier, samme utdata (`bank_bakgrunn.py`):

| | Lokalt (Anders' Mac) | Prod (Dokploy) |
|---|---|---|
| Kilde | `boker.db`, hele banken | `bank_utdrag.db`, utdrag i volumet |
| Embedder | bge-m3 (Ollama) | mistral-embed (ai-proxy), samme som cachen |
| Terskel | kalibrerte bånd, MØRKT slippes ikke inn | ikke kalibrert ennå: fail-closed, ingen bankposter slippes inn |
| På når | `--bank` / `bank_bakgrunn=True` | utdraget kan bygges, men bakgrunn holdes stengt til terskelen er validert |

Prod har ikke `boker.db`, og bankens bge-m3-vektorer kan ikke brukes med mistral-embed
(annet vektorrom). Derfor tas TEKSTEN til fagfeltets del av banken med
(`bank_proveniens` i profilen) og embeddes på nytt der søket kjører. Ingen ny inngående flate.
Første Mistral-måling (2026-09-26) fant et avstandsgap mellom 10 dekkede og 10 fjerne
spørringer. Manuell chunk-vurdering fant 3 direkte svar, 6 delvise bakgrunnstreff og ett
irrelevant treff. Det foerste maalesettet manglet tilgrensende kontroller og fastsatte ikke
alle tre baand; fail-closed forblir aktiv. Spoersmaal og vurderinger:
`data/mistral_bank_kalibrering_2026-09-26.json`.

En lokal sammenligning paa samme 4 732 chunks testet ogsaa BGE-M3, multilingual E5 og Nomic
Embed v2 MoE. Nomic brukte `search_document:`/`search_query:`-prefiksene og ga 768-dimensjonale
vektorer. Paa de 10 dekkede spoersmaalene laa forventet kilde oeverst i 7 tilfeller; etter
normalisering av sluttpunktum var kilden i topp 5 i 8 av 10. Manuell vurdering av toppchunkene
ga 7 direkte og 3 delvise svar. Avstandsintervallet for fjerne spoersmaal laa over de dekkede
i dette forsoeket, men nabokandidatene overlapper og er ikke en ren negativ kontrollgruppe.
Resultatene er utforskende og aktiverer ingen produksjonsterskel. Fullt maalesett, topp 5 og
manuelle vurderinger: `data/nomic_bank_kalibrering_2026-09-26.json`.

En paret syntesepilot paa to historiske queryer fra Ulven-profilens logg fant henholdsvis
tre og to lokale banktreff, men ingen av de fire svarene siterte en bankpost. Loggen
identifiserer ikke hvem som utforte sokene. En blind Opus-vurdering
foretrakk svaret uten bank for "nephrocalcinosis salmon" og svaret med bank for
"nephrocalcinosis"; det viser ingen konsistent fordel. Setningsdeleren er rettet for
referanser etter punktum, men maalet vurderer sitat-ID-er, ikke om kilden faktisk stoetter
paastanden. Utvalget er for lite for en generell nyttekonklusjon. Metode, raa svar og
vurdering: `data/ulven_syntese_bank_pilot_2026-09-27.json`.

En utvidet runde med full synteseflyt ble startet 2026-09-27. Forste paret fullforte, men
bankarmen returnerte tom fortelling og bare status/kildeliste. Kvalitetsmaalertallet
behandlet tom tekst som 100 prosent sitatdekning; dette er rettet, med regresjonstest.
Den dekkede velferdskontrollen ga 1 faktisk enhet med bank, hvor 1 manglet kilde etter
reparasjon, mot 14 uten bank og 0 som manglet kilde. Slaktekontrollen ga 1 enhet med bank
(1 uten kilde etter reparasjon, 0 bankreferanser) mot 9 uten bank og 0 som manglet kilde.
eDNA-nabokontrollen ga 3 enheter med bank og 6 uten bank; begge hadde 0 manglende kilder,
og bankarmen siterte ingen bankpost. Resultatene viser ingen tydelig nytte av bank i disse
tre kontrollene. Trykkvakten stanset enkelte modellkall; modellene ble kjørt sekvensielt, og
reparasjoner ventet til swap var under 85 prosent. Måledata og råsvar:
`data/ulven_syntese_bank_round2_2026-09-27.json`.

En full kontekstrevisjon med `truncate=false` fant 9 av 4 732 dokumentchunks over Nomic sitt
512-tokenvindu. De var 586-4 103 tokens med `search_document:`-prefiks og BOS/EOS; Ollama ville
ellers avkortet dem stille med standard `truncate=true`. Ingen av de ni ligger i topp 5 i de
lagrede kalibreringsspoerringene, men Nomic-resultatene dekker dermed ikke hele korpusteksten
trofast. Nomic er ikke klar for produksjonsbruk med dagens chunking. Se
`data/nomic_context_audit_2026-09-26.json` for chunk-ID-er og maaling.

En offline oppfoelgingsscreen 2026-11-05 maalte den lokale Ollama-taggen
`nomic-embed-text:latest` (vekt-SHA256 `970aa74c0a90ef7482477cf803618e776e173c007bf957f635f1015bfcfef0e6`),
som er en annen modell enn Nomic Embed v2 MoE over. Screeningen brukte 48 unike
haandskrevne sporsmaal fra de tre eksisterende probene og samme 4 732-chunkers
profilutvalg. 4 729 chunks ble embedda; tre ble avvist av den lokale 2 048-token-grensen
uten avkorting. Alle 48 sporsmaal ble embedda. Alle 10 forventede maalitler var i det
indekserte utvalget. Raa chunk-rangering traff eksakt normalisert maalittel 0/10 paa topp 1
og 1/10 i topp 5. En kontrollert rerun brukte den lokale henteveiens grense paa to chunks
per eksakt tittel; den traff fortsatt 0/10 paa topp 1, men 4/10 i topp 5. Alle 4 777 gyldige
embedding-hasher og alle 48 raa topp-fem-lister ble reprodusert eksakt fra forrige kjoering,
slik at endringen skyldes per-tittel-grensen. Den mest representerte tittelen utgjoer 813
av 4 732 chunks (17,2 prosent) og sto for 38 av 48 topp-1-plasser; etter tittelgrensen
sto den stoerste tittelen for en tredel av topp-fem-plassene. V2 MoE-baselinen over hadde 7/10
dekkede topp-1-treff og 8/10 normaliserte topp-fem-treff, men er en annen modell.
Resultatet er fortsatt en stoppgrunn for aa bruke denne modellen til reindeksering uten
videre feilsoking og blind relevansreview.
Dette var ikke en screening av hele 270 498-chunkers biblioteket, fastsatte ingen terskel
og godkjenner ikke produksjonsbruk eller en vektormigrering. Preregistrering, kjorekode,
prompt-tokenmaal og utfall per query/input: `data/nomic_offline_screen_prereg_2026-11-05.json`,
`ops/offline_embedding_screen.py`, `data/nomic_offline_screen_results_2026-11-05.json`,
`data/nomic_capped_screen_prereg_2026-11-05.json`, `ops/offline_embedding_screen_capped.py`
og `data/nomic_capped_screen_results_2026-11-05.json`.

En oppfoelging la til 10 haandskrevne nabokontroller som ber om konkrete maal eller detaljer
som ikke er oppgitt i utdraget. Mistral-avstandene var 0.4106-0.5855 mot 0.3958-0.5172 for
dekkede spoersmaal og 0.6189-0.6869 for fjerne. Nomic hadde 0.9373-1.0804 mot 0.7512-0.9643
og 1.1094-1.2345 i de samme gruppene. For begge modeller overlapper nabokontrollene med de
dekkede spoersmaalene, men ikke de fjerne. Toppchunkene ga hovedsakelig delvis bakgrunn; de
handlingsspesifikke detaljene manglet. Kontrollene er haandskrevne, ikke en blind fasit, saa
ingen terskel aktiveres. Rapporten har spoersmaal, topp 5, manuelle vurderinger og
annoteringsforbehold: `data/bank_near_control_experiment_2026-09-26.json`.

Sammenstilling av manuelt merkede topp-1-funn forklarer terskelvalget: Mistral direkte-treff
ligger paa 0.3958-0.5102 og irrelevante paa 0.4774-0.5412. For Nomic er intervallene
0.7512-0.9435 og 0.9154-1.0474. Avstandene overlapper mellom direkte og irrelevante funn;
avstand alene kan ikke trygt avgjore om bakgrunn skal slippes inn. Utvalget er lite og ikke
blindet, saa dette er en forklaring paa fail-closed, ikke en endelig kvalitetsevaluering.

Tokenrevisjonen viste at Nomic hadde avkortet ni korpuschunks under denne sammenligningen.
Resultatene over skal derfor leses som en utforskende maaling paa den faktisk innsendte teksten,
ikke som en ren fullkorpus-sammenligning. De lagrede topp 5 ble ikke paavirket direkte av disse
ni chunkene.

Gjennomgangen fant ogsaa at medianene i den foerste Mistral-rapporten brukte oevre midtverdi
for ti observasjoner. Oppsummeringen er rettet til gjennomsnittet av de to midterste
verdiene; raamalingene er uendret.

```bash
# 1. Pa Macen: boker.db -> JSONL + manifest (ren tekst, allerede lisensgatet), commit begge
venv/bin/python bank_utdrag.py eksporter
# 2. Etter deploy av den komplette, committede eksporten, i containeren:
docker exec <forskningssok-container> python bank_utdrag.py bygg --speil
docker exec <forskningssok-container> python bank_utdrag.py status
docker exec <forskningssok-container> python bank_utdrag.py verifiser
```

Manifestet inneholder formatversjon, radantall og SHA-256 av JSONL-bytene. `bygg --speil`
kontrollerer alle tre foer DB-endringer. Hvis eksporten stopper mellom publisering av JSONL
og manifest, stemmer ikke kontrollsummen, og speilbyggingen avvises. Ved vellykket speilbygg
lagres manifestversjon, radantall og hash i `bank_utdrag.db` sin `meta`-tabell, slik at en
kalibrering senere kan avvise et utdrag som ikke har identisk snapshot. Vanlig inkrementell
bygging fjerner disse snapshotfeltene, siden databasen da ikke lenger beviser samsvar med én
komplett eksport.

`verifiser` åpner databasen skrivefritt og sammenligner manifestet med snapshotfeltene,
tekstfeltene og ID-settene i tekst- og vektortabellen. Den returnerer detaljert JSON og exitkode
1 ved avvik; den re-embedder ikke og beviser ikke at vektorverdiene ble regnet riktig.

`bygg` uten `--speil` er inkrementell og lar ID-er som er fjernet fra eksporten bli liggende.
Bruk `--speil` bare med et komplett, kontrollert JSONL-snapshot; det re-embedder ID-er med
endret tekst, oppdaterer metadata og fjerner DB-ID-er som mangler i filen. Antall slettede
rapporteres under `fjernet`. Speilmodus avviser tom input som vern mot utilsiktet full sletting.
For en tilsiktet tom bank kreves ogsaa `--tillat-tom`.

Eksporten (2026-09-25) legger også art og temaer på hver chunk, regnet ut per ARTIKKEL (tittel + de
tre første chunkene, samme grunnlag som fasiten): `art_niva` (maal/naer/annet/ingen) og `tema` (se
`art_niva.py` og `tema.py`). `bygg` lagrer dem i `bank_utdrag.db` og oppdaterer eldre utdrag uten å
embedde på nytt. Syntese-prompten viser `Artsnivå=` og `Temaer=` for bankposter, og kildelisten viser
`[bok-bank, avstand ..., art=..., tema=...]`. Fra `boker.db` (lokalt) finnes ikke artikkelnivået, så der
klassifiseres tittel + den ene chunken (svakere; `art_grunnlag="chunk"`).

`bygg` nekter å blande modeller i ett utdrag (`meta.embed_modell`), og `sok()` nekter å søke
når spørringen ville brukt en annen modell enn utdraget. Uten `bank_utdrag.db` er oppførselen
uendret. Måling 2026-09-25: utdraget gir identiske avstander og treff som `boker.db` for samme
spørring (bge-m3-bygg av delutdrag), så eksport og bygg er trofaste.

## Artsnivå: hva handler dette om (2026-09-25, `art_niva.py`)

`arts_naer_tekst` er en ja/nei-test over én liste der generelle ord («fish», «aquaculture»)
står ved siden av selve målarten, så en sjøpølse-artikkel ble «artsnær». `art_niva.klassifiser`
gir i stedet fire nivå, med bevis (kilde og termer): `maal` (laksefisk), `naer` (annen/uspesifisert
fisk og akvakultur), `annet` (skalldyr, pattedyr, mennesker) og `ingen`. Termlistene bor i
`profiler/*.toml` (`[art.niva]`); en profil uten den faller tilbake til ja/nei og sier det
(`kilde="legacy"`). Signal, aldri filter: ingenting tas bort.

Syntese-prompten bruker nivået: bare `maal` blir DIREKTE_KANDIDAT (regel 5/6). Rangeringen
(`ranking.py`) bruker fortsatt `arts_naer_tekst`, uendret.

Målt mot en håndlest fasit på 145 artikler (`tests/fixtures/art_fasit.json`; bank-utdraget og en
fast-frø-trekning fra cachen; hash-delt i utvikling 78 / holdout 67). Fasiten er merket av én modell
før noen regel ble kjørt, ikke av et menneske, og usikre tilfeller er holdt utenfor.

| | maal-presisjon | maal-gjenfinning | fire nivå riktig |
|---|---|---|---|
| gammel ja/nei (tittel+tekst) | 25 % holdout / 33 % utvikling | 100 % | ikke definert |
| `art_niva` (holdout, målt én gang) | 92 % | 100 % | 91 % |
| `art_niva` (utvikling, justert mot) | 94 % | 100 % | 95 % |

Tre justeringsrunder mot utviklingsdelen (`salmo` traff «salmoides»/«salmonella», tittel-
rangering mot generelle ord, andelskrav for tekstbaserte maal-treff); holdout ble ikke sett før
sluttmålingen. Kjente svakheter: organismer utenfor listene blir `ingen` i stedet for `annet`
(4 av 6 holdout-feil), et laksederivat testet i rotter blir `maal` (MeSH sier «Salmon»), og
tekst på andre språk enn norsk/engelsk (japansk) treffer ikke. Mål på nytt med
`python art_niva_eval.py [--holdout]` etter enhver endring i termlistene.

### Temaer per artikkel (`tema.py`)

Bank-samlingene (`nyrehelse`, `vaksine`, `velferd`, ...) er navngitt etter søket som fant artikkelen,
og gir ett tema per artikkel. `tema.klassifiser` gir i stedet flere temaer utledet fra tittel og
tekst, med bevis: 14 temaer i profilen (`[tema]`: nyre, lever, bildediagn, maskinsyn, infeksjon, immun,
velferd, miljo, ernaring, genetikk, skjelett, reproduksjon, overvaking, okonomi). Tittelen gir temaet;
ellers kreves fire treff fordelt på tre ulike termer i teksten. Terskelene ble valgt med et rutenett
over utviklingsdelen (én enkelt omtale ga 55 % presisjon).

Målt på de 94 fiskerelaterte artiklene i fasiten (temaene er merket av én modell, flere temaer per
artikkel, én usikker utelatt): utvikling 78 % presisjon / 84 % gjenfinning / 59 % eksakt mengde; holdout
(målt én gang) **71 % / 84 % / 49 %**. Samling-som-tema på bank-artiklene: 57 % / 36 %, mot 71 % / 91 %
for innholdsavledet (dette delsettet inkluderer utviklingsartikler brukt til justering). Ikke koblet til
noen flate ennå; funksjonen er tilgjengelig for syntese, bank-eksport og Omfang.

## Overvåking — hva som dekker hva (2026-09-04)

Fire lag, og de ser ulike ting. Kartlagt før noe nytt ble bygget, i stedet for å legge en
fjerde sjekk oppå tre eksisterende:

| lag | hvem | ser |
|---|---|---|
| crash-loop | `silverbullet/ops/container_helse.py`, cron på noden hvert 10. min | at containeren restarter — dekker enhver container, også denne |
| HTTP oppe/nede | Uptime Kuma | at URL-en svarer |
| **feil inne i appen** | GlitchTip (`GLITCHTIP_DSN`) | 500-er og degradering mens containeren er frisk og HTTP er 200 |
| kilde-nåbarhet | «Om»-panelet via `/api/status` | om Europe PMC/OpenAlex/CORE/Crossref svarer NÅ |

Det tredje laget var hullet: Anders traff en ekte feil 2026-09-04 (sitering feilet fordi
embeddingen falt) mens containeren var frisk og forsiden svarte 200. Verken restart-telling
eller en HTTP-sjekk kan se det.

### Scoping av feilsporing — ikke alt som skjer er en alarm

Taksonomien er bokbankens (`modernnetworkobservability` §The art of alerts): event →
notification → alert → incident. `_skal_rapporteres` er porten:

- **Vær** (502/503/504 — kilden er nede): slippes IKKE gjennom. EBI lå nede i dagevis i
  september; uten porten ville hvert brukersøk blitt en hendelse.
- **Forventet avvisning** (400/404/422): brukerinput, ikke en bug. Slippes ikke gjennom.
- **Vår feil** (500, ufangede unntak): slippes gjennom.
- **Fanget degradering**: porten ser den ikke, så den rapporteres EKSPLISITT der den skjer
  (`_rapporter_degradering`). En feilende embedder gjør varme-panelet og «Lignende» stille
  tomme mens appen svarer 200 — en `except` uten rapportering er hvordan det ble usynlig.

### Uptime Kuma — `/health/ready`, offentlig

Helsesjekken følger husstandarden (`konsepter/helsesjekk`, arvet fra `ny-tjeneste-mal`),
ikke et endepunkt oppfunnet her. Første utkast VAR oppfunnet, og det var
`reimplementer-i-stedet-for-gjenbruk` (`misc/feilantagelser` 2026-08-29): standarden i
`rollesok/app/health.py` var bedre på tre punkter jeg ikke hadde tenkt på.

| sti | spør | konsument |
|---|---|---|
| `/health/live` | lever prosessen? Aldri disk, aldri nett | Docker HEALTHCHECK |
| `/health/ready` | kan vi ta trafikk? **Asserterer på innhold** | Uptime Kuma |
| `/health` | full detalj, bak `X-Internal-Key` | mennesker |

`/ready` er den som betyr noe: den svarer **503 hvis cachen er tom**, ikke bare hvis
endepunktet er nede. Det er FDR-065-lærdommen — *en monitor mot skallet melder grønt i
nedetid*. En tom cache kan ikke besvare et eneste søk.

**Live siden 2026-09-04:** Uptime Kuma, `status.lauvasdata.no/dashboard/25`, mot
`/health/ready` med Basic Auth. Sti-unntak fra auth ble PRØVD og forkastet — se
`integrasjoner/dokploy` §Path-feltet er DESTRUKTIVT: første forsøk tok ned hele tjenesten,
andre forsøk (egen Domains-rad, tomt Middlewares-felt) traff ikke. Legitimasjon i
monitoren er dessuten mer robust: den overlever en rutingsendring, et sti-unntak gjør det
ikke.

### Hva monitoren IKKE kan se — tre bevisste blindsoner

1. ~~**Kildene.**~~ **LUKKET 2026-09-04** — Anders godtok ikke blindsonen, og han hadde
   rett: motsetningen jeg satte opp (enten polle fire tredjeparter, eller være blind) var
   falsk. Det finnes en tredje vei: **registrer utfallet av de EKTE søkene**. Hvert søk et
   menneske gjør er allerede en prøve på om kilden lever, og den er gratis.

   `kilde_status`-tabellen bokfører `sist_ok`, `sist_feil` og **`feil_paa_rad`** per kilde.
   Telleren på rad er det som gjør det ærlig: «sist_ok er tre dager gammel» kan bety at
   kilden er nede ELLER at ingen har søkt på tre dager, mens en teller på rad bare kan
   vokse når noen faktisk prøvde.

   `/health/ready` melder da **`warn`, aldri `fail`** ved nede kilde — cachen svarer
   fortsatt, sitatbanken virker, «Lignende» virker. Å la EBI-nedetid gjøre monitoren rød
   ville vekket deg for en annens driftsavbrudd. Vil du VARSLES på det, sett en
   Kuma-monitor av typen **Keyword** på `"status":"pass"` ved siden av statuskode-monitoren
   — da skiller de to seg: én sier «tjenesten lever», den andre «alt den trenger virker».

   Kryssing av terskelen (3 feil på rad) rapporteres dessuten til GlitchTip som degradering
   — på KANTEN, ikke hver runde den vedvarer. En kilde nede i tre dager skal gi én
   hendelse, ikke tusen.
2. **Tom cache = rød, og det er riktig.** Prod starter med et TOMT volum (se §Embedder), så
   en fersk deploy eller et tapt volum gir 503 til noen har søkt første gang. En
   søketjeneste med tom cache kan ikke besvare noe, så «nede» er det ærlige svaret — men
   det betyr at monitoren varsler på en helt ny instans, og det skal ikke leses som en
   feil.
3. **Rotert passord = falsk rød.** Byttes Basic Auth-credentialen uten at Kuma oppdateres,
   svarer monitoren 401 og melder nede mens appen er frisk. Rotasjon av den nøkkelen må
   derfor alltid ha «oppdater Kuma-monitoren» som eget ledd.

⚠ **`/api/status` er IKKE en monitor-sti.** Den gjør fem utgående kall (Europe PMC,
OpenAlex, CORE, Crossref, EBI-referanser) for å svare på «er kildene nåbare nå». Hvert 60.
sekund blir det 7 200 kall til fire tredjeparter i døgnet, for å svare på et spørsmål om
VÅR tjeneste.

**Monitoren er fortsatt blokkert av ForwardAuth — bekreftet på nytt 2026-11-15.**

Alle stier, helse-stiene inkludert, svarer 401:

    $ curl -si https://forskningssok.lauvasdata.no/health/ready | head -3
    HTTP/2 401
    content-type: application/json
    server: uvicorn
    {"detail":"Ikke autentisert"}

Signaturen sier hvilken dør som stengte: JSON fra `uvicorn`, ingen
`WWW-Authenticate: Basic`. Det er **ForwardAuth** (portal-SSO), ikke Basic Auth. Kuma-
monitoren ble satt opp 09-04 med Basic Auth-legitimasjon — den legitimasjonen ble
irrelevant samme dag, da Middlewares-referansen ble byttet til
`forskningssok-forwardauth@docker`. En fersk offentlig GET 2026-11-15 svarte fortsatt
401. Read-only `docker inspect` viste at Dokploys health-router finnes bare på `web`
(HTTP), mens HTTPS-routeren for samme host bruker
`forskningssok-forwardauth@docker,forskningssok-tilgang@file`. Derfor hjelper ikke den
eksisterende HTTP-ruteren Kuma-monitoren på HTTPS.

Det er blindsone 3 under («rotert passord = falsk rød»), utløst av noe teksten ikke
forutså: ikke en rotasjon, men et bytte av selve auth-MEKANISMEN.

**Og et sti-unntak er ikke lenger en bekvemmelighet — det er den eneste veien.** En
Basic Auth-gate kan en maskin passere med et credential. ForwardAuth krever en
portal-SESJONSCOOKIE, som en oppetidsmonitor ikke kan holde. Dette er husets kjente
`ForwardAuth dreper maskinveien`-mønster, nå i en tredje form: først MCP, så
smoketesten, nå Kuma.

Kandidat for kontrollert utrulling: en egen Traefik-router i `docker-compose.yml`s
labels, ikke i Domains-fanen. Den matcher bare `Host(forskningssok.lauvasdata.no)` og
`Path(/health/ready)`, bruker `websecure` + `letsencrypt`, setter eksplisitt priority
1000 og ruter til appens port 8000 uten middleware. Den smale stien svarer kun
`{"status": "pass"}`. Kandidatlabelene er forberedt i samme fil; de er ikke utrullet.
Dette unngår å gjøre `/health`, `/health/live` eller vanlige appstier offentlige.

Før produksjonsutrulling må Anders kontrollere Dokploys sammenslåtte labels og TLS-
inngang i staging. Aksept: HTTPS `/health/ready` gir 200 og nøyaktig statuskvittering;
`/health` og en vanlig appsti går fortsatt gjennom ForwardAuth; ugyldig TLS eller
konfliktende router stopper utrulling. Kuma-monitor `forskningssok-ekstern` (ID 25)
har nå `accepted_statuscodes=["401"]`, og siste heartbeat var `401 - Unauthorized`
merket Up. Etter at routeren gir 200, må Anders endre monitorens aksepterte koder til
`200-299`; ellers fortsetter monitoren å være grønn dersom ForwardAuth kommer tilbake.
Tidligere Domains/UI-forsøk tok tjenesten ned, så en vellykket repoendring alene er
ikke deploybevis.

Helse-stiene er allerede bygget for å tåle det: de lekker null tall (se under).

**Hva stien ville lekket om den var offentlig:** kun `{"status": "pass"}`. Ingen tall,
intet profilnavn, intet tjenestenavn — de bor bak `X-Internal-Key` på `/health`.
Testdekket (`test_helse_lekker_ingen_tall_uten_noekkel`). Disiplinen beholdes selv om
auth-gaten står foran: den er det som gjør et fremtidig sti-unntak trygt å innføre uten
å måtte revurdere hva som lekker.

## Kalibrering mot det ekte korpuset (2026-09-04)

Målt på 55 cachede papirer, 2 970 par-avstander. Tallene her er FRA denne cachen, ikke
universelle — et annet fagfelt vil ha en annen fordeling.

### Avstandsskalaen er ærlig, men bruker en tredjedel av stolpen

| | avstand |
|---|---|
| nærmeste par | 0,566 |
| p5 | 0,858 |
| median | **1,028** |
| p95 | 1,155 |
| fjerneste par | 1,266 |

Alle 2 970 par ligger i 0,57–1,27, altså et smalt bånd (spredning 0,097) — som forventet
når hele cachen er ett fagfelt. `naa_andel = 1 − avstand/2` gir da stolper mellom 37 % og
72 %, med median på 49 %.

**Det er riktig oppførsel, ikke en feil:** en homogen samling SKAL se homogen ut. Alternativet
(normalisering mot listas maks) ble prøvd og forkastet samme dag — den tegnet 5 % spredning
som tolv fulle stolper. Men det betyr at «nå»-stolpen bærer lite informasjon innenfor ett
fagfelt, og det er verdt å vite før man leser mye ut av 49 % mot 42 %.

### Metrikken stemmer i endene — spot-sjekket

Nærmeste par (0,566) er to japanske laksøkonomi-papirer; nest nærmest er to
nyrefysiologi-papirer. Fjerneste par kobler en genetikk-metode mot en by-scrapbook.
Embedding-avstanden gjør altså jobben sin.

### Det kalibreringen faktisk avslørte: artsaksen kan ikke skille fagfelt

41 av 55 papirer fikk `arts_naer=True`. Sju av dem er ikke fiskehelse:

- **«A Salmon Arm scrapbook»** — Salmon Arm er en by i British Columbia. Et STEDSNAVN,
  samme homonym-klasse som legemiddelnavnet «salmon calcitonin». Lagt i `kollisjoner`.
- **Seks lakseøkonomi-papirer** (Research Papers in Economics, Japan Fisheries Research
  and Education Agency) — pris, tilbud/etterspørsel, betalingsvilje.

⚠ **De seks er IKKE falske positive, og det er poenget.** De handler faktisk om laks.
Predikatet svarer korrekt på sitt eget spørsmål — *«nevner dette målarten?»* — og
problemet er at å NEVNE laks ikke er det samme som å handle om laksens HELSE. En
kollisjonsfrase kan ikke fikse det: «salmon» står med rette i tittelen.

Det er en manglende **fagfelt**-dimensjon i domeneprofilen, ikke en feil i artsaksen. Ikke
bygget — å legge til en tredje akse endrer rangeringen for alle treff, og det bør måles før
det gjøres. Notert her så neste person ikke prøver å kurere det med flere kollisjonsfraser.

### Domene-aksen var strukturelt blind for én hel kilde

Eksperiment kjørt for å teste min EGEN påstand over (at det mangler en fagfelt-dimensjon).
`domene_naer` båndes FØR `arts_naer`, så spørsmålet var om den allerede skiller
fiskehelse fra lakseøkonomi.

**Delvis.** Den fanget 0 av 6 økonomipapirer — riktig — men løftet bare **7 av 34** ekte
fiskehelse-papirer. De øvrige 27 havnet i samme bånd som økonomien, sortert på år og
siteringer: et ferskt prispapir slår da et eldre patologipapir.

Rotårsaken var ikke en kort liste. **15 av 55 papirer kommer fra CORE, og der bærer
`tidsskrift`-feltet ARKIVNAVNET** — «Bergen Open Research Archive», «NTNU Open»,
«State Library of Oregon Digital Collections». `domene_naer` matcher på tidsskriftnavn og
kunne derfor aldri treffe dem; feltet inneholder noe annet enn det predikatet leter etter.

To av arkivnavnene er likevel ekte norske marinmiljøer, og de manglet i `fagmiljoer`:
**NTNU** og **Bergen/UiB** (Havforskningsinstituttet ligger i Bergen). Lagt til — med
forhåndsregistrert forventning om at de skulle løfte nøyaktig de to norske og ingen andre.
Det holdt: begge de løftede er ekte nefrokalsinose-papirer, og Japan/Genova/Cardiff/Oregon
forble uløftet.

⚠ **Fire tidsskrifter ble bevisst IKKE lagt til**, selv om det ville hevet tallet:
Pathogens, BMC genomics, Physiological Reviews, Frontiers in veterinary science. De
publiserer fiskearbeid, men er ikke fiskehelse-tidsskrifter, og en hviteliste med dem ville
løftet humanmedisinske papirer i samme tidsskrift like høyt. Å legge dem inn ville vært å
tilpasse instrumentet til korpuset — samme feil som å legge «Fish Proteins» i MeSH-lista
etter å ha sett resultatet.

**Og en korreksjon av min egen måling:** økonomi-filteret jeg brukte i første runde bommet
på 3 av 9 (nøkkelordlista var for kort), så «seks økonomipapirer» over er egentlig ni.
Instrumentet som teller falske positive kan selv være ufullstendig.

### Og det som IKKE kunne kalibreres

`_KILDE_TERSKEL = 3` (feil på rad før en kilde regnes som nede) står fortsatt ukalibrert.
Instrumentet ble bygget samme dag, så det finnes null data om hvor ofte et Europe PMC-kall
feiler forbigående. Å velge et tall nå ville vært å gjette og kalle det måling. Terskelen
kan først kalibreres når `kilde_status` har samlet noen ukers ekte søk.

## Tips for domeneavgrensning

Et bart `nephrocalcinosis`-søk treffer mest human-medisin (nyrestein hos mennesker
dominerer literaturvolumet). Legg til artstermer for oppdrettsdomenet, f.eks.
`"nephrocalcinosis salmon"` eller `"nephrocalcinosis aquaculture smolt"` — ærlig
uten-gjetning-prinsippet betyr at verktøyet ikke stille legger til artsfilter du ikke ba om.
Se også §Species-trap-motvekt over — treff utenfor målarten flagges, ikke filtreres.

## Testet

322/322 tester (`pytest -q`), alle mocket/offline unntatt live-verifiseringen i denne
README-en. Dekker: embedder-valget (AI_PROXY_URL → ai-proxy, ellers lokal bge-m3 — se
§Embedder), delt DB-sti på tvers av bank.py/adapters (§Deploy), parsing av ekte Europe
PMC/OpenAlex/CORE-felt (inkl. lisens/OA-status),
TTL-cache (ingen dobbelt HTTP-kall — `tilgang()` og `konsepter()` deler cache-nøkkel),
kilde-feil ≠ stille tomt resultat (verifisert BÅDE mocket og mot en ekte 503 live for alle
tre kilder), fler-kilde-dedup (DOI/tittel på tvers av Europe PMC+CORE), ADR-013-banding
(ferskt+domenenært+artsnært slår eldre+høyt-sitert+urelatert/annen-art) — nå bevist i
BÅDE hovedsøket OG `bank.py`s relasjonelle paneler (en artsfjern/domene-fjern nabo som er
NÆRMERE i ren avstand plasseres likevel etter, se §Species-trap-motvekt), embed-cache er
idempotent og skiller nær fra fjern (`--lignende`), citation-gap-matching (DOI- og
tittel-match ekskluderer korrekt, whitespace/tegnsetting-robust, PMID-løse DOI-papirer
faller korrekt til OpenAlex uten unødvendig 422), emnesøk-med-treff feilrapporteres aldri
som «ingen treff», slett av sitater/utkast gir ærlig 404 på ukjent id, fire rapportmaler
(kildesamling/sitatnotater/citation-gap/omfang) i både Markdown og PDF, species-trap-caset
fra 2026-09-02 reprodusert som regresjonstest, og evidensniva-mønstre gjenkjennes/degraderer
ærlig til «Ukjent design» uten treff.
