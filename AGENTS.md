# AGENTS.md: Foreldrekontroll for Windows 11

## Hva prosjektet er

Et interaktivt PowerShell-skript (5.1, som følger med Windows 11) som setter opp foreldrekontroll
på en Windows 11-PC med bare Windows sine egne verktøy: egen standardkonto for barnet, skjermtid
med varsler og utlogging, app-sperre (AppLocker, eller Software Restriction Policies på Home),
Wi-Fi-filtre, familie-DNS med SafeSearch og nettleserregler, og sperre for VPN og proxy. Alt kan
fjernes igjen fra menyen. Menyene finnes på norsk og ukrainsk. Repoet er offentlig på GitHub,
med MIT-lisens.

- `Setup-Foreldrekontroll.ps1`: menyen og alt oppsettet
- `Haandhever.ps1`: kjøres hvert minutt som SYSTEM (skjermtid og DNS)
- `Start-Foreldrekontroll.cmd`: starter oppsettet som administrator
- `lang/uk.psd1`: ukrainske tekster (den norske teksten er nøkkelen)
- `README.md` (norsk) og `README.uk.md` (ukrainsk)

## Test og utgivelse

Testene kjøres uten Windows, med PowerShell 7:

```sh
pwsh -File tests/Test-Oversettelser.ps1     # alle tekster oversatt, plassholderne stemmer
pwsh -File tests/Test-Logikk.ps1            # Wi-Fi-filtrene, konfigurasjonen, AppLocker-reglene
pwsh -File tests/Test-EtterOppdatering.ps1  # bruk på nytt etter Windows-oppdateringer
pwsh -File tests/Test-Kulturer.ps1          # ukrainsk grensesnitt på norsk, engelsk og ukrainsk Windows
bash tools/lag-utgivelse.sh                 # Foreldrekontroll-<versjon>.zip fra det som er committet
```

`lag-utgivelse.sh` henter versjonen fra `$AppVersion` i `Setup-Foreldrekontroll.ps1`, nekter hvis
noe ikke er committet, rydder byggemappen, og stopper hvis pakken har binærfiler eller lange
streker.

## Regler

- **Teksten på norsk er nøkkelen** i `lang/uk.psd1`. Hver ny tekst skal ha ukrainsk oversettelse,
  og `Test-Oversettelser.ps1` må gå rent. Hold `README.md` og `README.uk.md` like i innhold.
- **Det ukrainske grensesnittet skal virke på alle språkversjoner av Windows,** og menybokstavene
  skal kunne tastes med ukrainsk tastaturoppsett (`Test-Kulturer.ps1`).
- **Slå opp grupper med SID,** aldri med navn, så det virker på alle språkversjoner.
- **Barnekontoen er aldri administrator.**
- **Anlegg-nettverk** (Anlegg pluss et tall, i alle skrivemåter) er alltid sperret, i alle moduser,
  og kan aldri tillates. Endringer her skal dekkes av `Test-Logikk.ps1`.
- **Spill skal virke og ikke bli tregere:** ingen DLL-regler i AppLocker, håndheveren kjører med
  lav prioritet og endrer DNS bare når den faktisk er feil, og brannmuren rører ikke spilltrafikk
  (UDP 500 og 4500 er åpne for Xbox-nettverket).
- **Alt skal kunne fjernes fra menyen (11).** Hold «Kjente begrensninger» i README sanne og
  oppdaterte.
- **Innstillingene lagres trygt:** forrige versjon som `config.json.bak`, og kan ingen av filene
  leses, endres ingenting.
- **Bruk på eget ansvar:** test på en PC du kan sette tilbake.

## Shared rules (all of the owner's projects)

- **Do it now:** do what is asked for now. Do not move it to later, to the next release or to TODO.md unless the request says so; writing it in TODO.md is not doing it. If something really stops it, say so at once, in the first line of the reply, with the reason and one question. A guess about battery, time, cost or risk is not a reason: ask. A reported fault is a request to fix it. This lifts no other rule. Before saying "done", go through everything that was asked for and list first what is not done.
- **Git:** commit after each logical step and push straight after every commit.
- **No long dashes,** in any language: no em dash (U+2014), en dash (U+2013), figure dash (U+2012) or horizontal bar (U+2015). This covers code comments, commit messages, docs, game and UI text, letters and chat. Use a comma, colon, full stop or brackets instead, an ordinary hyphen (-) in compound words, and "to" / «til» or a hyphen in ranges (1990-1995). Only text that must match a real source exactly (real program output, a quoted title) keeps its dashes.
- **Words:** never use the Norwegian word «ærlig» in anything written in the owner's name.
- **Privacy:** never put the owner's name or e-mail address in a User-Agent or any request to an outside service; use a generic User-Agent. Secrets and test-account files are never printed, copied or committed.
- **Texts for the owner or sent in the owner's name:** everything in writing. No phone numbers or "call me" in letters, and never ask for a written reply (the recipients have no other way to reach the owner, so it is not mentioned at all). Only when a contact form demands a phone number, say that all contact is by e-mail only.
- **Writing for the owner:** short sentences, bullet lists, bold lead-ins.
- **Clean builds:** clean the build tree (old outputs and intermediate folders for that target) before every build that someone will run or test, and check that what you hand over is fresh, the expected version and the right variant. Never remove anything the build does not recreate (keystores, downloaded SDKs, third_party/).
- **Databases:** never write directly to a live database and never point a test suite at one. Live changes go only through owner-approved migrations and the project's scripts. One connection per script, no tight query loops.
