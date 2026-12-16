# JARVIS – brukarmanual

> **Status:** JARVIS køyrer på `jarvis.hanses.no` sidan 2026-12-15 (kapittel 2, 4 og 7). Stemma (kapittel 3) er deploya sidan 2026-12-15; lyd og mikrofon er ikkje stadfesta av brukaren enno. Kapittel merkte *Planlagt* skildrar ingenting som fungerer i dag.

## 1. Kva JARVIS er
JARVIS er ein assistent du kan skrive eller snakke med. Han svarar ut frå notata dine, kan hugse ting du ber han om, og kan byte mellom ulike AI-modellar, både Claude i skya og lokale modellar på din eigen PC. Han seier alltid kva modell som svarar.

## 2. Kom i gang — *i drift*
1. Opne `https://jarvis.hanses.no` i Chrome. Cloudflare ber deg først logge inn med e-postkode (Cloudflare Access).
2. Deretter ber JARVIS om **tilgangskoden** din. Koden hugsar nettlesaren i 30 dagar. Skriv du feil fem gonger, blir du sperra ute i 15 minutt.
3. Du ser **galaksen** med notata dine (sjå kapittel 2b): kvart notat er ei kule, farga etter mappa det ligg i. Jo fleire lenker eit notat har, jo større er kula. Linjer viser lenker mellom notat.
   - Klikk på eit notat for å fly dit og lese det. Berre notatet og naboane lyser, resten blir dimma. Klikk i tomrommet (eller **✕ Nullstill** øvst) for å nullstille.
   - **Venstrepanelet:** *Knutepunkt* viser dei mest lenka notata (klikk for å fokusere). *Krefter* endrar kor langt notata støyter frå kvarandre og kor lange lenkene er. *Visning* vel om namna skal stå under knutepunkta, under alle eller ingen, og slår sakte rotasjon av og på.
   - **Høgre side:** gruppene med tal på notat (klikk for å lyse opp ei gruppe), og J.A.R.V.I.S.-ringen med talet på notat, status (*KLAR* eller *TENKJER*) og modellbrikka. Når JARVIS tenkjer, blir ringen gul og snurrar raskare. Har du slått på «reduser rørsle» i operativsystemet, står ringen stille.
   - **◎ Tilpass** øvst viser heile galaksen. Rører du ikkje noko på 8 sekund, roterer han sakte igjen.
   - På smal skjerm (mobil) er sidepanela skjulte.
4. Skriv eit spørsmål i feltet nedst, til dømes «Kva er opningstidene?». JARVIS svarar kort ut frå notata og viser kva notat han brukte. Finst ikkje svaret i notata, seier han det.
5. **Kjeldene i galaksen:** brukte han 1–3 notat, flyg kameraet til det første, lyser det og naboane opp og opnar notatet. Brukte han 4 eller fleire, lyser heile klynga utan at kameraet flyttar seg. Småprat som «God kveld» flyttar ingenting.

## 2b. Notata dine — *i drift*
JARVIS les notata sine frå Unraid-sharen **`notes`**. Det er ei vanleg mappe med `.md`-filer, så du kan bruke kva program du vil.
1. Opne mappa frå PC-en: trykk Windows-tasten + R, skriv `\\192.168.1.10\notes` og trykk Enter. Logg inn som `hanses` om du blir spurd.
2. **Obsidian (tilrådd):** installer Obsidian, vel **Open folder as vault** og vel `\\192.168.1.10\notes`. Det går òg an å kople mappa til ein stasjonsbokstav først (Utforskaren → *Kopl til nettverksstasjon*).
3. **Undermapper** blir grupper med eigen farge i galaksen. **Lenker** skriv du som `[[Namnet på notatet]]`.
4. Nye, endra og sletta notat kjem med i JARVIS innan ti sekund. Last inn sida på nytt for å sjå dei i galaksen.
5. JARVIS les berre notata. Han endrar eller slettar ingenting.

Mobilen kan ikkje opne mappa direkte enno. Synkronisering til mobil (til dømes Syncthing) er *planlagt*.

## 3. Snakk med JARVIS — *i drift, lyd og mikrofon ikkje stadfesta enno*
Krev **Chrome eller Edge**. Talegjenkjenninga i nettlesaren sender lyden til Google (Chrome) eller Microsoft (Edge) for tolking, sjå kapittel 7.

1. Trykk **🎙** til venstre for spørsmålsfeltet. Første gong spør nettlesaren om lov til å bruke mikrofonen. Ringen viser **LYTTAR**.
2. Snakk som vanleg. Det du seier, kjem i feltet medan du snakkar. Ein kort pause midt i ei setning er greitt: JARVIS ventar 0,9 sekund etter siste ord før han sender heile setninga.
3. Ringen viser **TENKJER** (gul) og så **SNAKKAR** medan svaret blir lese høgt. Notatet står på skjermen; JARVIS les aldri opp heile notat.
4. Trykk **🎙** igjen for å slutte å lytte.

**Helsing:** etter første klikk seier JARVIS «Hei, sjef.». Talet på notat står i ringen.

**Stemme:** under *Stemme* i venstrepanelet vel du stemma. Norske stemmer står øvst, og ei norsk mannsstemme blir vald automatisk om ho finst. Valet blir hugsa i nettlesaren. Edge har dei beste norske naturstemmene.

**Stille fane:** legg til `?mute=1` i adressa (`https://jarvis.hanses.no/?mute=1`). Då snakkar JARVIS aldri i den fana. Nyttig ved testing.

**Kommandoar** (gjeld både tale og skriving):

| Seier eller skriv du | Skjer |
|---|---|
| «stopp», «vent», «ti stille», «hysj» (åleine) | Han sluttar å snakke med ein gong. «Stopp brenninga i morgon» er eit vanleg spørsmål. |
| «byt til sonnet», «bytt til billig», «skift til opus 5.5» | Byter modell (same reglar som brikka, kapittel 4) |
| «vis meg notatet Opningstider», «opne notatet om Budsjett 2027» | Opnar notatet med det **eksakte** namnet. Er namnet ikkje eksakt, går det som spørsmål til JARVIS. |
| «Jarvis, …» først | Blir godteke som tiltale og fjerna |
| Alt anna | Spørsmål til JARVIS |

Vekkjeord (lytte heile tida og reagere på «Jarvis») er ikkje bygd enno.

## 4. Byt modell — *i drift (knapp og stemme)*
- Brikka under J.A.R.V.I.S.-ringen viser modellen som svarar no, til dømes **OPUS 5.5**.
- Klikk på brikka og skriv kva du vil byte til: «sonnet 5.5», «haiku», «opus 5» eller namnet på ein hjerne, som «billig». «normal» eller «tilbake» går tilbake til standardmodellen.
- Ukjende eller tvetydige namn («opus 6», «opus 5, 2») blir **avviste**, og du får lista over modellar som finst. JARVIS gjettar aldri.
- Bytet varer til JARVIS blir starta på nytt. Då er det standardmodellen att.
- Svaret viser alltid kva modell som faktisk svara. Avslår ein modell, kan Anthropic svare med ein reservemodell, og då står det namnet i brikka.

## 5. Hugs og finn att — *Planlagt (fase 3)*
«Jarvis, remember that …» lagrar eit notat. Du kan spørje om det straks.

## 6. Vis skjermen — *Planlagt (fase 3)*
Del skjermen og spør kva JARVIS ser.

## 7. Personvern og kva som går til skya
Når du spør JARVIS om noko:
- **Spørsmålet**, **opptil seks notat** som passar (maks 1500 teikn frå kvart) og **dei siste seks spørsmåla og svara** i samtalen blir sende til Anthropic (Claude), gjennom Claude Code på abonnementet ditt. Andre notat blir ikkje sende.
- Svara går av same kvote som når du brukar Claude Code elles.
- All trafikk mellom nettlesaren og JARVIS går gjennom **Cloudflare** (tunnel og Access).
- Samtalehistorikken ligg berre i minnet til JARVIS og blir sletta ved omstart.
- API-nøklar og tilgangskoden ligg berre på serveren, aldri i nettlesaren.
- **Stemma:** når du brukar 🎙, sender nettlesaren lyden til Google (Chrome) eller Microsoft (Edge) for å gjere han om til tekst. Teksten går så til JARVIS som eit vanleg spørsmål. Opplesinga skjer i nettlesaren. Ei privat løysing med Whisper på din eigen PC er planlagd (fase 4).
