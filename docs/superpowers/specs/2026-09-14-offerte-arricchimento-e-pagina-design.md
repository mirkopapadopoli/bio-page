# Offerte: arricchimento automatico dei negozi e redesign della pagina

**Data:** 2026-09-14
**Repo coinvolti:** `bio-page` (pagina `offerte.html`), `BotTelegram` (agente Metapic, VPS)
**Stato:** design approvato in chat, in attesa di revisione del documento

## 1. Contesto e problema

`offerte.html` è la landing di "Affari al Volo" per il traffico Meta ads. Il ricavo è **CPC Metapic** (centesimi per click verso lo store) più eventuale commissione sulla vendita: la metrica che conta è il click qualificato verso lo store.

Oggi la pagina è un elenco di negozi noti senza un motivo per cliccare. Il lavoro fatto a mano il 13-14/09 (loghi ufficiali, testi, categorie in `offers-copy.json`) copre i 21 negozi attuali, ma **ogni negozio che il bot aggiungerà in futuro uscirà senza logo, con il titolo grezzo Metapic e una categoria dedotta male**.

Obiettivo prima di partire con le ads:
1. ogni negozio, attuale e futuro, arriva sulla pagina completo senza intervento manuale oltre a un tap su "Approva"
2. la pagina dà all'utente mobile un motivo concreto per cliccare entro pochi secondi

## 2. Fuori scope

- estrazione codici sconto e sconti dal nuovo formato API Metapic (problema noto, lavoro separato)
- bug `_offers_unchanged` che ignora `expiry`, duplicati (es. Aliexpress x2)
- card prodotto con prezzi (idea sospesa, eventuale altro dominio)
- migrazione a React/shadcn
- strumenti di analytics (Clarity), ottimizzazione delle ads

## 3. Contratto dati

### `offers.json` — proprietà del bot
Invariato. Ricostruito da zero dal bot a ogni run approvato. **Mai modificato a mano.**

### `offers-copy.json` — overlay editoriale
Chiave = `brand` esatto come in `offers.json`. Tutti i campi opzionali.

```json
{
  "JBL": {
    "headline": "Audio premium JBL: qualità e design",
    "description": "…",
    "perks": ["…", "…", "…"],
    "tip": "Consiglio pratico per pagare meno",
    "category": "tech",
    "intents": ["casa", "regalo"],
    "domain": "jbl.it",
    "logo": "img/logos/jbl.svg",
    "logo_checked": "2026-09-15",
    "generated": "2026-09-15"
  }
}
```

- `category` ∈ `moda, beauty, tech, casa, famiglia, sport, ristoranti, viaggi, marketplace`
- `intents` ⊆ `regalo, vestirmi, tech, casa, viaggio, uscire`
- `generated`: data di generazione AI; assente = scritto a mano
- `logo_checked`: data dell'ultimo tentativo automatico di trovare il logo, anche fallito
- `description` e `perks` restano nel file (utili per usi futuri e SEO) ma non sono più mostrati nella card

**Regola di precedenza:** il bot aggiunge solo campi mancanti. Un campo già presente non viene mai sovrascritto, a mano o generato che sia.

### Immagini
`img/logos/<slug>.<svg|png|jpg|webp>`, slug kebab-case dal brand, max 300 KB, raster con lato corto ≥ 128 px.

## 4. Parte 1 — Bot: arricchimento dei negozi

### Flusso (dentro `metapic_agent_job`, dopo `matcher.build_offers`)

```
new_offers ─► enrich.find_missing(new_offers, overlay attuale del clone)
                 │  brand senza voce, o con campi obbligatori mancanti
                 ▼
            per ogni brand (sequenziale, timeout per brand):
              ai.generate_card(brand, titolo campagna, dominio) ─► JSON validato
              logos.fetch(brand, dominio) ─► bytes + estensione | None
                 ▼
            proposta = {offers, enrichment: {brand: campi, logo_file}}
```

L'arricchimento **non blocca mai la proposta**: un errore AI o logo produce una voce parziale e un avviso nel messaggio.

Condizione di proposta: oltre al caso attuale (offerte cambiate), si propone anche quando le offerte sono invariate ma l'arricchimento ha **prodotto almeno un campo nuovo** (testo o logo). Tentativi tutti falliti non generano proposta, così un negozio "impossibile" non manda un messaggio ogni giorno. Serve per il backfill dei negozi attuali (§6).

### `bot/ai.py`
Nuova funzione `generate_json(prompt, schema, cfg) -> dict`, separata da `rewrite_title` (che resta invariata col suo limite di 100 token).

Provider nuovo `openrouter`:
- `POST https://openrouter.ai/api/v1/chat/completions`, header `Authorization: Bearer $OPENROUTER_API_KEY`
- `response_format: {type: json_schema, json_schema: {name, strict: true, schema}}`
- `reasoning: {enabled: false}` — **obbligatorio**: col ragionamento attivo Qwen3.8 Flash consuma tutti i token nel ragionamento e restituisce `content: null` (verificato il 14/09: 1500/1500 token di reasoning)
- `max_tokens: 600`, timeout 30 s
- solleva eccezione su HTTP ≠ 200, `content` nullo o JSON non valido: gestita dal chiamante

### `bot/metapic_agent/enrich.py`
- `find_missing(offers, overlay, today) -> dict[str, set]`: per ogni brand, i campi da tentare
  - testo: uno qualsiasi tra `headline, tip, category, intents` mancante
  - logo: `logo` mancante **e** `logo_checked` assente o più vecchio di 30 giorni
- `build_prompt(brand, title, domain) -> str`, con queste regole esplicite:
  - italiano, niente emoji
  - `headline` ≤ 60 caratteri, orientata al beneficio
  - `description` ≤ 180, `perks` esattamente 3 da ≤ 40 caratteri
  - `perks` descrivono **cosa vende** il negozio, non promesse di servizio
  - vietato citare percentuali, codici, prezzi, spedizioni, resi, garanzie o sezioni del sito che non compaiono nel titolo della campagna
  - `tip` ≤ 120 caratteri, consiglio d'acquisto generico e plausibile per quel tipo di negozio
- `validate(card) -> dict`: tronca le lunghezze, forza 3 perks, `category` fuori lista → `marketplace`, `intents` filtrati sulla lista (vuoto ammesso)
- `merge(overlay, brand, card, logo_path, today) -> overlay`: aggiunge solo i campi assenti, imposta `generated`

### `bot/metapic_agent/logos.py`
In ordine, fermandosi al primo risultato valido:
1. Wikimedia Commons API: ricerca `"<brand> logo"` nel namespace File, preferendo SVG; `imageinfo` per l'URL
2. sito del brand: `apple-touch-icon` (≥ 180 px) dall'HTML della home
3. nessun logo: la pagina mostra il fallback (§5)

Validazione: content-type immagine, SVG che inizia con `<svg` o `<?xml`, raster aperto con Pillow e lato corto ≥ 128, dimensione ≤ 300 KB.
Il dominio arriva da `Campaign.domain`; se assente, da `scraper.resolve_real_domain`. I link `*.mpic.link` stanno dietro Cloudflare e non si risolvono: in quel caso niente logo automatico.

### Proposta Telegram (`render_proposal`)
Aggiunge una sezione:

```
🆕 Negozi da completare (2)
• JBL — tech · casa, regalo · logo ✅
  «Audio premium JBL: qualità e design»
  💡 ⚠️ da verificare: Controlla la sezione outlet…
• Nuovo Brand — marketplace · logo ❌ · ⚠️ AI non disponibile
```

Messaggio > 4096 caratteri: si spezza in più messaggi, bottoni sull'ultimo.

La proposta salvata in DB include `enrichment` con i soli campi testuali e il percorso dei loghi scaricati. I file logo stanno in `data/metapic_logos/<proposal_id>/` (volume Docker persistente); la cartella viene cancellata dopo apply, rifiuto o scadenza del TTL di 48 h.

### `apply_proposal`
Dopo `write_offers`: legge `offers-copy.json` dal clone, applica `merge` per ogni brand (incluso `logo_checked` anche quando il logo non è stato trovato), copia i file logo da `data/metapic_logos/<proposal_id>/` in `img/logos/`, poi un unico `commit_and_push` (fa già `add -A`). Messaggio di commit: `chore: update offers and enrich N stores from Metapic agent`.

### Configurazione (`config.yaml`)
```yaml
metapic_agent:
  enrich:
    enabled: true
    provider: openrouter
    model: qwen/qwen3.8-flash
    max_per_run: 25
```
Separato dalla sezione `ai:` (resta disattivata: non tocca i post del canale).

### Test (`tests/`, stile esistente con `requests` simulato)
- `generate_json`: payload con `reasoning` disattivato e `response_format`; `content` nullo → eccezione
- `validate`: categoria sconosciuta, perks 2/5, stringhe troppo lunghe, intents non validi
- `merge`: campo esistente non sovrascritto, campi mancanti aggiunti, `logo_checked` aggiornato anche senza logo
- `find_missing`: logo non ritentato prima di 30 giorni
- job: tutti i tentativi falliti e offerte invariate → nessuna proposta
- `find_missing`: voce completa esclusa, voce parziale inclusa
- `logos`: SVG valido, raster troppo piccolo scartato, HTML al posto di immagine scartato
- job: AI che fallisce → proposta comunque inviata; offerte invariate + arricchimento → proposta inviata

## 5. Parte 2 — Pagina `offerte.html`

### Ordine delle sezioni
1. **Hero compatto**: logo, titolo "Le offerte dei negozi che ami, con i consigli per pagare meno", **6 riquadri intenzione** (🎁 Regalo · 👗 Vestirmi · 📱 Tech · 🏠 Casa · ✈️ Viaggio · 🍽️ Uscire), sotto un link testuale secondario a Telegram
2. **Consigliati oggi**: 3 card
3. **Filtri**: categorie (pill su desktop, `<select>` su mobile) + "♥ Salvate"
4. **Griglia** di tutte le offerte
5. **Blocco Telegram** unico
6. **Come funziona**, footer

Rimossi: blocco Telegram a metà pagina, CTA Telegram primaria nell'hero, sezione "Top con codice" come sezione separata (i negozi con codice entrano nei consigliati con priorità).

### Riquadri intenzione
- tap → filtro per `intents` (combinato con categoria e Salvate) e scroll alla griglia
- riquadro attivo evidenziato, secondo tap lo disattiva
- riquadri senza negozi associati non vengono mostrati
- parametro URL `?intent=regalo` applicato al caricamento (per le ads), come l'attuale `?cat=`

### Consigliati oggi
- punteggio: scadenza entro 7 giorni +2, codice presente +2, `tip` presente +1
- a parità, ordine pseudo-casuale con seme = data locale `YYYY-MM-DD`: stessa selezione per tutti nella stessa giornata
- restano visibili anche nella griglia sottostante, così un filtro non fa mai sparire un negozio
- nascosta se ci sono meno di 3 offerte attive

### Card
```
[LOGO 56px]  JBL                        ♥
Audio premium JBL: qualità e design
💡 Controlla la sezione outlet…
[ Apri JBL → ]              Scade tra 3 giorni
```
- l'intera card è cliccabile verso lo store; cuore e bottone codice fermano la propagazione
- click → evento `click_offer` come oggi
- con codice: il bottone diventa "Copia CODICE e apri JBL", copia e apre lo store dopo 600 ms (comportamento attuale delle featured, esteso a tutte le card)
- badge "Nuovo" e scadenza relativa invariati

### Card di fallback (overlay assente o incompleto)
- logo mancante → cerchio con l'iniziale del brand su colore derivato dal nome
- `headline` mancante → titolo Metapic ripulito (parte prima di `|`, `—` o `:`)
- `tip` mancante → riga omessa
- categoria mancante → quella del bot; intents mancanti → negozio visibile solo senza filtro intenzione

### Invariati
Meta Pixel ed eventi, cookie banner, preferiti in `localStorage`, empty state, "Come funziona", sticky bar mobile, performance (render da JSON, opacity per evitare layout shift).

## 6. Parte 3 — Backfill dei 21 negozi attuali

Nessun codice dedicato. Primo run del bot con `enrich.enabled: true`: tutte le voci attuali mancano di `tip` e `intents`, quindi finiscono in "Negozi da completare". Headline, logo e categoria esistenti non vengono toccati. Mirko rivede i 21 consigli nel messaggio Telegram e approva, oppure rifiuta e si correggono a mano in `offers-copy.json`.

## 7. Rilascio

Ordine obbligato:
1. **Pagina** con la card di fallback, compatibile con l'overlay attuale (senza `tip`/`intents` funziona). Test manuale di Mirko in locale, poi push su `main` (Netlify).
2. **Bot**: sviluppo e test in `~/Code/BotTelegram`. Il repo non ha remote verso la VPS: la modalità di sincronizzazione va chiesta a Mirko. Riavvio container.
3. Run manuale dalla dashboard → revisione della proposta di backfill → approvazione.

## 8. Rischi

| Rischio | Mitigazione |
|---|---|
| AI inventa fatti (spedizioni, outlet, sconti) | regole nel prompt, `tip` marcato "da verificare", approvazione umana |
| AI non disponibile o quota esaurita | arricchimento parziale, proposta comunque inviata, card di fallback |
| Logo sbagliato (omonimi su Commons) | anteprima "logo ✅" nella proposta; correggibile sostituendo il file |
| Messaggio Telegram troppo lungo con 21 negozi | split in più messaggi |
| Negozio senza logo reperibile riproposto ogni giorno | `logo_checked` + nuovo tentativo solo dopo 30 giorni; nessuna proposta se nulla di nuovo |
| Sessione Metapic scaduta (scade circa ogni 2-3 settimane) | fuori scope; già documentato in `docs/metapic-agent.md` |

## 9. Criteri di accettazione

- un negozio nuovo in Metapic compare sulla pagina con headline, consiglio, categoria, intenzioni e logo dopo un solo "Approva", senza editare file
- una voce scritta a mano in `offers-copy.json` resta identica dopo qualsiasi run del bot
- con l'AI spenta la proposta arriva comunque e la pagina non mostra card rotte
- su mobile (375 px) hero con i 6 riquadri visibile senza scroll; un tap su un riquadro porta a una lista filtrata
- ogni click su card o bottone genera `click_offer`
