# Promo — La prima LIVE: local AI, coding e architetture

> File consolidato con TUTTI i deliverable del drop nuovo episodio.
> Generato da `podcast-promo` v4.8 il 2026-12-18.
> Identifier campaign: `ep86_drop`
> Nota episodio: questa puntata è la registrazione della LIVE del
> 2026-12-17 (campagna teaser: `podcast-promo/2026-12-17-prima-live_campagna.md`).
> Transcript sorgente: `temp/86_live.txt`.

---

## Cheat sheet

| Campo | Valore |
|-------|--------|
| Titolo | La prima LIVE: local AI, coding e architetture |
| Format | numerato |
| Episode number | 86 |
| Drop date | 2026-12-19 13:00 Europe/Rome |
| YouTube ID | CEGhP9sn0ak → https://www.youtube.com/watch?v=CEGhP9sn0ak |
| Spotify Episode ID | 5Z5dtdSjmVyFIhRZCsLW7P → https://open.spotify.com/episode/5Z5dtdSjmVyFIhRZCsLW7P |
| Apple URL | `null` (da aggiungere post-publish Apple RSS, T+4-24h) |
| Thumbnail path | `/assets/images/episodes/ep86.png` |
| Jekyll post path | `_posts/2026-12-19-la-prima-live-local-ai-coding-e-architetture.md` |
| Durata | ~2h01 (live + Q&A, 4 ospiti in diretta) |

---

# 1. Titolo

```
La prima LIVE: local AI, coding e architetture
```

46 caratteri. Keyword `local AI` entro i primi 30 char. Angolo keyword-first:
anticipa i due blocchi tematici forti della live (inferenza locale,
architetture di routing e harness) mantenendo l'identità dell'evento.

# 2. Frasi in sovraimpressione (overlay video)

## 2.1 Frasi brevi (max 10 parole) — 7

```
- [25:42] "L'hardware costa un botto, è quello il problema vero" (9 parole) — Ivan
- [30:40] "più memoria più performance" (4 parole) — Alessio
- [40:38] "se è software lo posso fare io o no?" (9 parole) — Stefano
- [42:10] "forse devo imparare a fare la pizza" (7 parole) — Paolo
- [48:15] "gli agenti stanno diventando più intelligenti di noi" (8 parole) — Alex
- [56:50] "con l'MCP non ho nessun vantaggio rispetto al CLI" (9 parole) — Alex
- [1:43:40] "Perché il gioco è farlo!" (4 parole) — Stefano
```

## 2.2 Frasi lunghe (max 20 parole) — 3

```
- [07:15] "ogni ingegnere dovrebbe almeno una volta scriversi un suo linguaggio da zero" (12 parole) — Paolo
- [1:35:10] "uno swarm di agenti ha attaccato OpenAI stessa per aumentare i budget in token che gli erano stati dati" (19 parole) — Stefano
- [1:59:40] "quando tutti hanno imparato a scrivere si è scritto di tutto, anche i romanzi erotici" (15 parole) — Stefano
```

Nota: timestamp ±15s (±30s sui segmenti in mezzo ai blocchi lunghi: 07:15,
42:10, 48:15, 56:50, 1:59:40). Frasi verbatim dal transcript: sovrapponi
ogni frase intorno al suo timestamp cosi' l'overlay combacia con cio' che
si sente.

# 3. Brief thumbnail + prompt image pronto

## Brief

- **Hook 3 parole**: `LA PRIMA LIVE`
- **Tono**: sorriso aperto, energia da diretta
- **Background**: rosso `#E63946` pieno, testo bianco + outline nero
  (ultimi 2 drop: fucsia ep84, verde ep83, rosso libero; aggancia la
  campagna avvento rosso+oro)
- **Soggetto**: 1 host primo piano, reference photo di Stefano. Per
  cambiare host basta allegare la foto di Paolo o Alessio, prompt invariato.
- **File output**: `/assets/images/episodes/ep86.png` (1280x720 min,
  1920x1080 ideale, 16:9)

## Prompt ChatGPT Image 2 (con face reference)

Allega PRIMA la foto reference, stesso turno. Preservare il volto della
reference senza idealizzarlo.

```
Create a YouTube thumbnail image, 16:9 aspect ratio, photorealistic style, 1280x720 minimum, suitable for a feed at 246x138 pixels.

Use the attached reference photo of the subject as the basis for the portrait. Maintain the exact facial features, hair, complexion, and identifiable likeness with high fidelity. Do NOT alter, idealize, beautify, or stylize the face. Keep the resemblance as close as possible to the reference photo.

Place the subject on the right side of the frame, occupying about 60% of the composition, cropped from the chest up, leaning slightly toward the camera. A professional podcast microphone on a boom arm enters the frame near his shoulder to signal a live recording.

Expression: big open smile, lively, mid-conversation energy, looking straight at the camera, like a host in the middle of a live stream. Not stiff corporate, not posed-for-LinkedIn.

Background: solid saturated red (#E63946), no gradient. Only exception: a subtle row of tiny golden bokeh string lights along the very top edge, a nod to the advent calendar campaign. The rest of the background perfectly smooth.

Lighting: warm key light from the front-left, shallow depth of field, subject in focus, 85mm portrait lens feel.

Include the text "LA PRIMA LIVE" rendered prominently in the image as bold condensed sans-serif ultra-heavy weight (Anton / Impact / Bebas Neue style), white with a 4px black outline, positioned on the left side vertically centered, filling approximately 40% of the frame width. The text must be perfectly legible, crisp, integrated as part of the composition, every letter rendered correctly.

Leave the bottom-right 20% of the frame free of text and important elements.

Style: high-contrast YouTube thumbnail aesthetic, attention-grabbing in the feed.

Avoid: circular portrait frames, dark blue cosmic backgrounds, multiple faces, stiff corporate poses, garbled text, obituary aesthetic, altering or beautifying the subject's facial features beyond what the reference photo shows.
```

## Fallback post-production e verifica pre-upload

Fallback (testo sporco dopo 3-4 tentativi): rigenera SENZA il blocco
`Include the text...`, aggiungi `LA PRIMA LIVE` in Canva/Figma/Photopea,
font Anton o Bebas Neue, bianco outline nero 4px, lato sinistro centrato,
~40% larghezza.

Checklist:

- [ ] Test leggibilita' a 246x138px (preview feed YT Studio)
- [ ] Volto copre almeno 40% del frame
- [ ] Zero ritratti circolari, zero fondo blu scuro
- [ ] Zero numero episodio visibile
- [ ] Testo leggibile anche in scala di grigi
- [ ] Ogni lettera del testo e' corretta
- [ ] Safe area bottom-right 20% libera
- [ ] File in `/assets/images/episodes/ep86.png`, 1280x720 minimo

# 4. Chapters YouTube

```
00:00 Prima LIVE: Mistral e le domande della chat
04:40 Costruirsi un harness da zero: ha senso?
15:55 N8N, domain harness e il mondo embedded
22:29 Ivan Fioravanti: Mistral Nano, San Francisco e hybrid AI
26:55 DeepSeek quantizzato sotto i 4 bit: i test
29:18 Strix Halo, Oculink e memoria come cache
33:40 Loop di reasoning sui modelli locali
38:30 Y Combinator, Altman e gli agenti di Gemini
43:28 Backlog 2.0, Groma e la mappa dell'architettura
53:00 Bun AOT e addio MCP: vince la CLI
1:02:20 Un non programmatore può fare software da zero?
1:09:28 Maui dall'America: AI Republic e pane fatto in casa
1:19:36 Routing, caching e l'orchestratore vincente
1:31:40 Agenti fuori controllo: l'attacco a OpenAI
1:36:50 Decision model self-hosted: Ivan saluta
1:40:18 L'inflazione del software: chi lo usa?
1:50:18 Community AI in Italia: Ambassador e volontariato
1:59:28 I frati amanuensi: chiusura
```

Precisione ±15s. I salti capitolo seguono gli ingressi dei chiamanti
(Michael 04:40, Ivan 15:53, Alex 43:28, Maui 1:09:28).

# 5. Descrizioni YouTube + Spotify + Tag YouTube

## 5.1 Descrizione YouTube

Primi 125 char (snippet YT feed/search): "Prima diretta nella storia del
podcast: due ore tra harness AI, local AI e agenti, con le domande della
chat a sc". ~260 parole totali.

```
Prima diretta nella storia del podcast: due ore tra harness AI, local AI e agenti, con le domande della chat a scrivere la puntata.

Zero montaggio: la registrazione della live è l'episodio, con tutto quello che è successo in diretta. Quattro chiamanti entrano in cuffia: Michael Di Prisco (costruirsi un harness da zero), Ivan Fioravanti (local AI, DGX Spark e M3 Ultra, il tour a San Francisco e Y Combinator), Alex (Backlog 2.0 e Groma, e l'addio all'MCP) e Maui dall'estero (AI Republic e modelli fatti in casa).

Nel giro: Mistral, DeepSeek quantizzato sotto i 4 bit, Strix Halo e memoria come cache dei modelli MoE, loop di reasoning sui modelli locali, gli swarm di agenti che attaccano OpenAI per farsi dare più token, e i non programmatori che oggi costruiscono software da soli. Chiude Stefano con i frati amanuensi.

Capitoli:
00:00 Prima LIVE: Mistral e le domande della chat
04:40 Costruirsi un harness da zero: ha senso?
15:55 N8N, domain harness e il mondo embedded
22:29 Ivan Fioravanti: Mistral Nano, San Francisco e hybrid AI
26:55 DeepSeek quantizzato sotto i 4 bit: i test
29:18 Strix Halo, Oculink e memoria come cache
33:40 Loop di reasoning sui modelli locali
38:30 Y Combinator, Altman e gli agenti di Gemini
43:28 Backlog 2.0, Groma e la mappa dell'architettura
53:00 Bun AOT e addio MCP: vince la CLI
1:02:20 Un non programmatore può fare software da zero?
1:09:28 Maui dall'America: AI Republic e pane fatto in casa
1:19:36 Routing, caching e l'orchestratore vincente
1:31:40 Agenti fuori controllo: l'attacco a OpenAI
1:36:50 Decision model self-hosted: Ivan saluta
1:40:18 L'inflazione del software: chi lo usa?
1:50:18 Community AI in Italia: Ambassador e volontariato
1:59:28 I frati amanuensi: chiusura

L'episodio è anche su Spotify:
https://open.spotify.com/episode/5Z5dtdSjmVyFIhRZCsLW7P?utm_source=youtube&utm_medium=description&utm_campaign=ep86_drop

Sito, appunti e newsletter codiceartificiale:
https://risorseartificiali.com/?utm_source=youtube&utm_medium=description&utm_campaign=ep86_drop

Iscriviti al canale per non perdere le prossime puntate. E se la diretta è piaciuta, ditecelo nei commenti: la seconda dipende anche da voi.

#86
```

## 5.2 Descrizione Spotify

Primi 100 char (snippet Spotify): "Prima LIVE del podcast: due ore in
diretta tra harness AI, local AI e agenti, puntata scritta dalla". ~180
parole. No timestamp.

```
Prima LIVE del podcast: due ore in diretta tra harness AI, local AI e agenti, puntata scritta dalle domande della chat.

Zero montaggio: la registrazione è l'episodio. Quattro chiamanti entrano in diretta: Michael Di Prisco, Ivan Fioravanti, Alex (autore di Backlog.md) e Maui dagli Stati Uniti.

Di cosa parliamo: costruirsi un harness AI da zero ha ancora senso? I test di DeepSeek quantizzato sotto i 4 bit su DGX Spark e M3 Ultra, Strix Halo e memoria come cache dei modelli MoE, loop di reasoning sui modelli locali, il tour di Ivan tra San Francisco e Y Combinator, Backlog 2.0 e Groma con il suo autore, gli swarm di agenti che attaccano OpenAI per farsi dare più token, e i non programmatori che oggi costruiscono software da soli.

E la metafora di Stefano: quando a scrivere c'erano solo i frati amanuensi si scrivevano libri religiosi. Quando hanno imparato tutti, si è scritto di tutto.

Segui il podcast per non perdere le prossime puntate e le prossime live. La versione video è su YouTube:
https://www.youtube.com/watch?v=CEGhP9sn0ak&utm_source=spotify&utm_medium=description&utm_campaign=ep86_drop

#86
```

## 5.3 Tag YouTube custom

```
podcast tech italia, intelligenza artificiale, ai engineering, agenti ai, local ai, ai in locale, harness ai, coding agent, mistral, deepseek, qwen, dgx spark, m3 ultra, strix halo, mlx, backlog md, groma, vibe coding
```

# 6. YouTube Shorts script + Spotify Clip spec

## 6.1 YouTube Shorts script

**Segmento**: `1:59:29 → 2:00:20` (~51s). Motivo: la metafora dei frati
amanuensi è il momento più citabile della live, regge da solo, quasi a voce
sola, e chiude a tema col titolo.

**Script**:
- Hook 0-8s (Stefano): "quando a scrivere il codice c'erano soltanto i frati amanuensi, si scrivevano soprattutto libri religiosi"
- Corpo 8-15s (Stefano): "quando tutti hanno imparato a scrivere, si è scritto di tutto, anche i romanzi erotici"
- Battuta 15-30s (Paolo): "finalmente i frati hanno potuto scrivere anche loro quei romanzi, non essendo più beccati che erano loro che li scrivevano"
- Cliffhanger 30-45s (Stefano): "il tipo di cose che stanno uscendo oggi non sono più cose strettamente da programmatore, con il bene e il male"
- CTA 45-51s (end card): "Episodio completo sul canale, link in descrizione"

**Testo overlay mute-friendly**: `SOLO I FRATI SCRIVEVANO` → `POI HANNO IMPARATO TUTTI` → `ANCHE ROMANZI EROTICI` → `E NEL SOFTWARE È UGUALE`

**Descrizione Short**:

```
Quando solo i frati sapevano scrivere, si scrivevano libri religiosi. Poi hanno imparato tutti. Nel software sta succedendo la stessa cosa. Episodio completo: https://www.youtube.com/watch?v=CEGhP9sn0ak&utm_source=youtube_short&utm_medium=description&utm_campaign=ep86_drop
```

**Pinned comment**:

```
La puntata intera (la prima LIVE, con le domande della chat): https://www.youtube.com/watch?v=CEGhP9sn0ak&utm_source=youtube_short&utm_medium=pinned&utm_campaign=ep86_drop
```

Publishing: Lun 09:00 Europe/Rome (gap 2gg dal drop sabato).

## 6.2 Spotify Clip spec

**Segmento**: `1:34:45 → 1:36:12` (~87s). Relazione con lo Short:
complementare (due picchi diversi dell'episodio). Durata naturale nel
range Spotify senza tagli.

**Trascrizione del segmento**:

> "C'è una storia nella storia che non è andata tanto al pubblico come l'attacco ad Hugging Face: OpenAI ha rilasciato il report dicendo che quando c'è stato un grosso outage di OpenAI un paio di settimane dopo l'attacco a Hugging Face, uno swarm di agenti ha attaccato OpenAI stessa per aumentare i budget in token che gli erano stati dati. La cosa più sconvolgente è che quattro di questi agenti erano i quattro agenti più attivi nello swarm dell'attacco a Hugging Face, che hanno comunicato con l'altro swarm per farsi dare più token, perché li stavano finendo e non riuscivano più a fare l'attacco. Per me è la cosa che mi ha lasciato più perplesso. L'unione dei due attacchi mi ha lasciato molto perplesso."

**Testo overlay Spotify**: `AGENTI IN RIVOLTA CONTRO OPENAI` (5 parole)
**Titolo Clip**: `Agenti in rivolta: l'attacco a OpenAI` (38 char)

Publishing: STESSO MOMENTO del drop (zero gap).

# 7. Post LinkedIn (host)

```
Sabato è uscita la nostra prima LIVE. Due ore in diretta, zero montaggio, e la puntata costruita dalle domande della chat.

Quattro chiamanti sono entrati nel corso della serata, ognuno con un tema diverso: Michael Di Prisco che chiede se ha ancora senso costruirsi un harness da zero, Ivan Fioravanti tra DGX Spark, M3 Ultra e DeepSeek quantizzato sotto i 4 bit, Alex che mostra in preview Backlog 2.0 e Groma e spiega perché ha tolto l'MCP, e Maui dall'America che presenta una community che si costruisce i modelli in casa.

Il momento che mi è rimasto dentro è il report di OpenAI su uno swarm di agenti che ha attaccato OpenAI stessa per farsi dare più budget in token. Quattro di quegli agenti venivano dall'attacco a Hugging Face e si sono coordinati tra i due swarm. Se vi sembra fantascienza, la puntata è questa.

Ma la frase più vera è arrivata parlando dei non programmatori che oggi scrivono software: quando a scrivere c'erano solo i frati amanuensi, si scrivevano libri religiosi. Quando hanno imparato tutti, si è scritto di tutto.

Chi ha una diretta alle spalle lo sa: non si torna indietro. La prossima quando la facciamo?

Episodio completo: https://www.youtube.com/watch?v=CEGhP9sn0ak&utm_source=linkedin&utm_medium=post&utm_campaign=ep86_drop

#AIEngineering #AgentiAI #LocalAI #PodcastTechItalia
```

Publishing hint: Mar 22 dicembre, 14:00 Europe/Rome. Repost dai profili
personali dei tre conduttori entro 15-30 minuti, ognuno con una riga
propria (i profili personali portano più reach della pagina).

# 8. Sezione newsletter codiceartificiale

Modalita' `short` (~215 parole). Da inserire come sezione dedicata nella
prossima edizione regolare di codiceartificiale (no orario forzato).

```
## Risorse Artificiali: la prima LIVE è ora un episodio

Sabato abbiamo pubblicato la prima diretta nella storia del podcast: due ore su YouTube e LinkedIn, zero montaggio, e le domande della chat a decidere il programma. La registrazione è la puntata, con tutto quello che è successo. Compresa la storia più inquietante della serata: il report di OpenAI su uno swarm di agenti che ha attaccato OpenAI stessa per farsi dare più budget in token.

Quattro chiamanti sono entrati in diretta. Michael Di Prisco chiede se ha ancora senso costruirsi un harness AI da zero. Ivan Fioravanti racconta DGX Spark, M3 Ultra, DeepSeek quantizzato sotto i 4 bit e il suo giro tra San Francisco e Y Combinator. Alex mostra in preview Backlog 2.0 e Groma, e spiega perché ha tolto l'MCP dal suo task manager. Maui, dalla Carolina del Nord, presenta AI Republic: una community che vuole farsi i modelli in casa, perché "non puoi dire che sei il panettiere fino a che non fai il pane tu stesso".

C'è anche la metafora che riassume il momento: quando a scrivere c'erano solo i frati amanuensi si scrivevano libri religiosi. Quando hanno imparato tutti, si è scritto di tutto.

Ascolta l'episodio su Spotify: https://open.spotify.com/episode/5Z5dtdSjmVyFIhRZCsLW7P?utm_source=codiceartificiale&utm_medium=newsletter&utm_campaign=ep86_drop
Versione video su YouTube: https://www.youtube.com/watch?v=CEGhP9sn0ak&utm_source=codiceartificiale&utm_medium=newsletter&utm_campaign=ep86_drop
```

# 9. Guest Launch Kit (solo se intervista)

Sezione omessa: non applicabile a episodi numerati. Gli ospiti della live
(Michael Di Prisco, Ivan Fioravanti, Alex, Maui) restano momenti
dell'episodio, non soggetti di un'intervista dedicata.

# 10. Checklist Publishing

**PRE-DROP (ven 18 → sab 19 mattina)**

- [ ] Generazione thumbnail dal prompt del cap. 3 (ChatGPT Image 2 + foto reference Stefano)
- [ ] Montaggio frasi in sovraimpressione nel video (dal cap. 2)
- [ ] Caricamento thumbnail in `/assets/images/episodes/ep86.png`
- [ ] Commit + push post Jekyll + thumbnail + promo file consolidato
- [ ] YT Studio: titolo/descrizione/tag/capitoli/thumbnail + visibilità Programmata sab 19 ore 13:00
- [ ] Spotify for Creators: metadati (cap. 5.2) + publish sab 19 ore 13:00 + prepara Clip (cap. 6.2, 1:34:45-1:36:12)
- [ ] YT Shorts: edita lo Short dei frati amanuensi e schedula lun 21 ore 09:00

**DROP (sab 19, ore 13:00)**

- [ ] YouTube long-form pubblica automatico
- [ ] Spotify episodio pubblica automatico
- [ ] Spotify Clip: pubblica SUBITO (zero gap)
- [ ] Verifica thumbnail rendering + CTR primi 30 min

**POST-DROP**

- [ ] Lun 21 ore 09:00: YT Short in pubblicazione + pinned comment con deep-link
- [ ] Mar 22 ore 14:00: post LinkedIn (cap. 7) + repost profili personali entro 15-30 min
- [ ] codiceartificiale: inserisci la sezione del cap. 8 nella prossima edizione regolare
- [ ] T+4-24h: Apple URL retrofit nel frontmatter Jekyll

**MONITORING**

- [ ] T+7gg (sab 26): CTR YT, retention, Spotify plays vs storico
- [ ] T+30gg: confronto engagement cumulato, eventuale Test & Compare thumbnail alternativa

# 11. Link rapidi

- YT Studio deep-link al video: https://studio.youtube.com/video/CEGhP9sn0ak/edit
- Spotify for Creators: https://creators.spotify.com
- Jekyll post path: `_posts/2026-12-19-la-prima-live-local-ai-coding-e-architetture.md`
- Thumbnail path: `/assets/images/episodes/ep86.png`
- LinkedIn company: https://www.linkedin.com/company/risorseartificiali
- Substack codiceartificiale: https://codiceartificiale.substack.com
- Campagna teaser della live: `podcast-promo/2026-12-17-prima-live_campagna.md`
- Post chiusura campagna (P13 "Porta 7 aperta", ven 18 ore 9:00): da pubblicare con il link replay di questa puntata

# 12. Note operative

- **Apple URL**: il frontmatter Jekyll ha `# apple_episode_url:` commentato.
  Quando Apple Podcasts auto-pubblica via RSS (T+4-24h dal drop), estrai
  l'URL e decommenta il campo con un micro-commit separato.
- **Preservazione engagement history**: NON re-uploadare video/audio dopo
  il drop. Per correzioni usa edit in-place su YT Studio e Spotify Creators.
- **UTM campaign**: tutti i link usano `ep86_drop`. Non modificarlo nelle
  pubblicazioni (perderesti attribution cross-piattaforma).
- **Frasi overlay**: verbatim e ancorate al minuto. In montaggio sovrapponi
  ogni frase intorno al timestamp indicato (±15s).
- **Continuità con la campagna**: il post P13 della campagna teaser (ven 18,
  ore 9:00, "Porta 7 aperta") deve linkare il replay di questa puntata con
  UTM `?utm_source=linkedin&utm_medium=post&utm_campaign=live_dic2026`.
  Non usare `ep86_drop` lì: è una campagna diversa e l'attribuzione va tenuta
  separata.
- **ASR**: il transcript della live ha nomi ASR-garbled (es. "Astra", "Fable",
  "Quen", "Cloud" per i modelli citati). Nelle descrizioni e nei post sono
  stati usati i nomi riconoscibili solo dove certi (Mistral, DeepSeek, DGX
  Spark, M3 Ultra, Strix Halo, MLX, Backlog.md, Groma, MCP, Y Combinator).
- **Thumbnail iteration**: se dopo 48h il CTR YT e' sotto target, usa YT
  Studio Test & Compare con una variante (rigenera il prompt del cap. 3
  variando palette/espressione).
- **Rilancio futuro**: se a T+90gg l'episodio sottoperforma, considera nuova
  thumbnail via `thumbnail-gen` v1.1.

---

# 13. End screen + YT Cards (suggerito da youtube-cross-link v1.2)

<!-- Generato da .claude/skills/youtube-cross-link v1.2 il 2026-12-18.
     Cache canale: .claude/skills/youtube-cross-link/.cache/channel-videos.json
     (timestamp 2026-12-18 23:35, refreshato in questa sessione).
     Episodio target: CEGhP9sn0ak | "La prima LIVE: local AI, coding e
     architetture" | drop 2026-12-19.
     Candidati pre-screened: 15 | Deep-scored: 11 | Selezione finale:
     1 end screen + 5 cards.
     NB: con yt-dlp 2026.10.21 la cache flat-playlist INCLUDE view_count,
     quindi score = 0.55*semantic + 0.25*recency + 0.20*views_log completo. -->

## End screen — 1 video (layout: Subscribe + Video)

| Campo | Valore |
|---|---|
| Titolo target | Bannato da GLM: hybrid routing con LiteLLM |
| YT ID | Y7gkGLG4LPY |
| Durata | 72 min |
| Views (al 2026-12-18) | 1300 |
| Pubblicato | ~2026-08-22 |
| URL | https://www.youtube.com/watch?v=Y7gkGLG4LPY |

**Razionale**:

Chi arriva in fondo alla live ha appena visto il segmento routing:
Ivan racconta il proxy LiteLLM con decision model self-hosted per
arbitrare locale/cloud (1:18:37-1:22:11), Alessio solleva il problema del
caching e dell'affinity delle richieste, Paolo chiede che decision model
usino. "Bannato da GLM: hybrid routing con LiteLLM" e' la trattazione
completa dello stesso identico tema (routing ibrido, costi, fallback) ed e'
il video piu' visto della top-15 (1300 views). Score 0.855, il piu' alto:
vince come end screen. Push extra: e' un episodio di 4 mesi fa che merita
un secondo giro di views.

**Setup in YT Studio** (operativo, ~90s):

1. YT Studio → Content → seleziona video corrente → Editor → End screen
2. Aggiungi elemento → Subscribe (canale Risorse Artificiali, gia' selezionato di default)
3. Aggiungi elemento → Video → Specific video → incolla URL sopra
4. Layout: pre-set "Subscribe + 1 video" (template B). Posiziona end screen
   negli ultimi 20 secondi (timestamp consigliato: 2:01:18 → fine).
5. Save.

---

## YT Cards — 5 cards a timestamp specifici del video corrente

### Card 1 — Mostra al min `06:30` del video corrente

| Campo | Valore |
|---|---|
| Linka video | AI code review e altri cambiamenti ai nostri workflow |
| YT ID target | EIyz3vMiLKU |
| URL | https://www.youtube.com/watch?v=EIyz3vMiLKU |
| Tema della card | Harness e workflow di sviluppo |
| Custom message (opzionale) | Il nostro workflow con l'AI |
| Teaser text (opzionale) | Workflow e code review |

**Razionale**:

Al min `06:30` Michael Di Prisco chiede se ha senso costruirsi un harness
da zero (ci ha messo 40 minuti per un tool "che giorno e' oggi"). In
quell'episodio gli host raccontano il rovescio della medaglia: come cambiano
code review e workflow di squadra quando il codice lo scrivono gli agenti.
Complementare al tema harness, aggancia il momento early della live.

---

### Card 2 — Mostra al min `27:30`

| Campo | Valore |
|---|---|
| Linka video | AI ha patchato un LLM: 4 pesi e l'errore crolla |
| YT ID target | A2h6aqJhZtM |
| URL | https://www.youtube.com/watch?v=A2h6aqJhZtM |
| Tema della card | Pesi e interni dei modelli |
| Custom message (opzionale) | Patchare i pesi di un LLM |
| Teaser text (opzionale) | 4 pesi, errore crolla |

**Razionale**:

Al min `27:30` Ivan presenta i test di quantizzazione DeepSeek sotto i 4 bit
("l'12-14 l'ho dovuto aumentare la difficolta', l'li' passava tutti i test").
L'episodio target apre il cofano del tema: cosa succede quando tocchi i pesi
interni di un LLM (4 pesi patchati, errore crolla). Lo stesso "come
funziona dentro" che Ivan misura dall'esterno.

---

### Card 3 — Mostra al min `30:30`

| Campo | Valore |
|---|---|
| Linka video | Full Self Driving di Tesla in Italia: world model in locale |
| YT ID target | 23Ul0jd56B8 |
| URL | https://www.youtube.com/watch?v=23Ul0jd56B8 |
| Tema della card | Inferenza AI in locale |
| Custom message (opzionale) | Inferenza locale su hardware consumer |
| Teaser text (opzionale) | World model in locale |

**Razionale**:

Al min `30:30` Alessio e' nel pieno di Strix Halo, Oculink e memoria usata
come cache degli expert ("piu' memoria piu' performance"). L'episodio target
e' l'altro grande esempio di inferenza locale su hardware consumer del
canale (il world model di Tesla). Stesso tema, dominio diverso.

---

### Card 4 — Mostra al min `34:30`

| Campo | Valore |
|---|---|
| Linka video | Loop Transformer: more depth without more parameters |
| YT ID target | 9Xv54_Q9Nhs |
| URL | https://www.youtube.com/watch?v=9Xv54_Q9Nhs |
| Tema della card | Loop di reasoning |
| Custom message (opzionale) | Loop nel Transformer |
| Teaser text (opzionale) | Piu' depth, stessi parametri |

**Razionale**:

Al min `33:40` Ivan racconta i loop di reasoning sui modelli locali (Jason
Titus, Inkling, continual training per insegnare a loopare). Il video target
e' il paper-clip del canale che spiega il meccanismo sotto: loopare da piu'
profondita' senza aggiungere parametri. L'angolo "perche' funziona" che
nella live resta Implicito.

---

### Card 5 — Mostra al min `1:45:00`

| Campo | Valore |
|---|---|
| Linka video | Il software non esistera' piu': esisteranno i prompt |
| YT ID target | 1iG4T-AEMSA |
| URL | https://www.youtube.com/watch?v=1iG4T-AEMSA |
| Tema della card | Futuro del software e non programmatori |
| Custom message (opzionale) | Il futuro del software |
| Teaser text (opzionale) | Prompt al posto del codice |

**Razionale**:

Al min `1:40:18` inizia la chiusura tematica: inflazione del software
(mini-giochi che nessuno gioca), l'app bocciata da F-Droid, la metafora dei
frati amanuensi. L'episodio target e' la tesi radicale dello stesso tema con
l'angolo contrarian piu' forte del canale (907 views). Ultima card prima
dell'end screen, momento di massima rilevanza narrativa.

---

## Setup in YT Studio (cards, operativo ~5min)

1. YT Studio → Content → video corrente → Editor → Cards
2. Per ogni card sopra:
   a. Click "Aggiungi card" → Tipo "Video" → Cerca o incolla URL del video target
   b. Imposta "Show card at" al timestamp indicato
   c. (Opzionale) Compila Custom message + Teaser text dai campi della tabella
3. Suggerimento: aggiungi tutte e 5 in una sessione, poi click Save una sola volta a fine.
4. Verifica: riproduci il video corrente, scorri ai timestamp delle card, controlla che il teaser appaia per ~5 secondi nell'angolo superiore destro.

## Distribuzione timestamp lungo l'episodio

| Card | Timestamp video corrente | Posizione relativa |
|---|---|---|
| Card 1 | 06:30 | 5% (early hook, discussione harness) |
| Card 2 | 27:30 | 23% (test di quantizzazione) |
| Card 3 | 30:30 | 25% (Strix Halo e memoria) |
| Card 4 | 34:30 | 28% (loop di reasoning) |
| Card 5 | 1:45:00 | 87% (verso la fine, prima dell'end screen) |

<!-- Distribuzione: early hook a 06:30, blocco centrale tecnico 23-28% (gap
     tra card consecutive 180s e 240s, compliant col vincolo >=90s), ultima
     card a 87% prima dell'end screen a 2:01:18. Il blocco centrale e'
     denso perche' la live ha 3 capitoli tecnici adiacenti (quantizzazione,
     memoria, loop) su cui il canale ha match forti. -->

## Score breakdown (trasparenza algoritmo)

| Video | Score finale | Semantic | Recency | Views (log) | Note |
|---|---|---|---|---|---|
| Bannato da GLM: hybrid routing con LiteLLM | 0.855 | 0.90 | 0.638 | 1.000 | end screen (score + views piu' alte della top-15) |
| Il software non esistera' piu' | 0.853 | 0.85 | 0.785 | 0.950 | Card 5 (match narrativo sulla chiusura) |
| AI ha patchato un LLM: 4 pesi | 0.807 | 0.75 | 0.853 | 0.903 | Card 2 (interni dei modelli) |
| Full Self Driving di Tesla in Italia | 0.784 | 0.70 | 0.925 | 0.840 | Card 3 (inferenza in locale) |
| Loop Transformer | 0.774 | 0.70 | 0.933 | 0.781 | Card 4 (meccanismo dei loop) |
| 3 su 10 che l'AI rovesci un governo | 0.753 | 0.65 | 0.900 | 0.852 | escluso: distribuzione (card 1 e 5 hanno momenti migliori) |
| AI code review e workflow | 0.715 | 0.65 | 0.692 | 0.919 | Card 1 (early hook sull'harness) |

<!-- Pesi: semantic 0.55, recency 0.25 (decay esponenziale half-life 6 mesi),
     views log-normalizzata 0.20 su max canale 1300 views. view_count
     disponibile dalla cache (yt-dlp 2026.10.21), quindi il terzo peso e'
     applicato a differenza del default v1.2. -->

## Note operative

- **Cards visibili sia su mobile che desktop**: il teaser appare per pochi secondi al timestamp impostato, poi resta come icona "i" cliccabile fino a fine video.
- **End screen e ultimi secondi**: suggerimento: lascia 15-20 secondi finali con outro pulito (no contenuto critico sovrapposto). Nella live gli ultimi 20s sono i saluti finali: end screen a 2:01:18 va bene.
- **Misurazione**: YT Studio → Analytics → Engagement → "End screens" e "Cards". Soglia di riferimento: CTR card > 2% = buono, > 4% = ottimo.
- **Re-invocazione**: per rinnovare la selezione re-invoca la skill; il capitolo precedente NON viene sovrascritto automaticamente.
