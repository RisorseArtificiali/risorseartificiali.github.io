# Promo — RSA e post-quantum: perché ruotare le chiavi ogni settimana

> File consolidato con TUTTI i deliverable del drop nuovo episodio.
> Generato da `podcast-promo` v4.8 il 2026-12-04.
> Identifier campaign: `ep83_drop`

---

## Cheat sheet

| Campo              | Valore                                                                            |
| ------------------ | --------------------------------------------------------------------------------- |
| Titolo             | RSA e post-quantum: perché ruotare le chiavi ogni settimana                       |
| Format             | numerato                                                                          |
| Episode number     | 83                                                                                |
| Drop date          | 2026-12-05 13:00 Europe/Rome                                                      |
| YouTube ID         | d66ewqFtkqc → https://www.youtube.com/watch?v=d66ewqFtkqc                         |
| Spotify Episode ID | 14mJM4ov8iQh65CXR5vfpS → https://open.spotify.com/episode/14mJM4ov8iQh65CXR5vfpS  |
| Apple URL          | `null` (da aggiungere post-publish Apple RSS, T+4-24h)                            |
| Thumbnail path     | `/assets/images/episodes/ep83.png`                                                |
| Jekyll post path   | `_posts/2026-12-05-rsa-e-post-quantum-perche-ruotare-le-chiavi-ogni-settimana.md` |

---

# 1. Titolo

```
RSA e post-quantum: perché ruotare le chiavi ogni settimana
```

59 caratteri. Keyword "RSA" nei primi 3. Numero puntata solo in `episode_number` e nel footer delle descrizioni.

---

# 2. Frasi in sovraimpressione (overlay video)

Citazioni verbatim dal transcript, ancorate al minuto in cui vengono pronunciate.

## 2.1 Frasi brevi (max 10 parole) — 7

```
[01:20] "Partiamo dalla domanda del giorno: avete rotato le chiavi?" (10 parole)
[05:25] "Ci sono pure troppe porte, troppi spifferi" (7 parole)
[11:35] "Internet si regge su due cose, HTTP e RSA" (9 parole)
[18:00] "Rallentiamo, rallentiamo, per favore, vi prego, rallentiamo" (6 parole)
[27:32] "È quella roba parcheggiata davanti a casa nostra" (8 parole)
[47:46] "Perdono i loro stessi pensieri" (5 parole)
[1:03:15] "Mi hanno sempre divertito le espressioni regolari" (7 parole)
```

## 2.2 Frasi lunghe (max 20 parole) — 3

```
[04:50] "È più facile che qualcuno entri da una delle infinite finestre aperte che di sicuro hai nella tua posizione" (19 parole)
[29:00] "A loro interessa che voi lo facciate girare sul vostro computer a casino o preferiscono vendervi un po' di cloud?" (20 parole)
[58:50] "Smettete di fare la review del codice e rivedete soltanto contract proof" (12 parole)
```

Nota: timestamp ±15s, frasi verbatim dal transcript (overlay combacia con l'audio). Sono normalizzate solo maiuscole e punteggiatura; le parole sono quelle del file sorgente.

---

# 3. Brief thumbnail + prompt image pronto

## Brief

- **Hook**: `RUOTA LE CHIAVI RSA`, su due righe ("RUOTA LE CHIAVI" sopra, "RSA" sotto, più grande). 19 char, 4 parole: togliere "RUOTA" o "RSA" farebbe perdere claim o keyword
- **Soggetto**: 1 host in primo piano a destra sul 60% del frame. Nessuna descrizione fisica nel prompt: la foto reference è la source of truth
- **Tono emozionale**: deciso / allerta (tema warning di sicurezza, senza drama)
- **Background**: verde `#39FF14`, pieno (ultimi 3 drop: arancione, rosso, giallo)
- **Testo**: nero `#000000`, bold condensed, senza outline, sinistra centrato in verticale, circa 40% della larghezza
- **File output atteso**: `/assets/images/episodes/ep83.png`, 1280×720 minimo, 1920×1080 ideale

## Prompt ChatGPT Image 2 (con face reference)

Allega la foto reale del soggetto nello stesso messaggio, prima del prompt.

```
Create a YouTube thumbnail image, 16:9 aspect ratio, photorealistic style,
1280x720 minimum, suitable for a feed at 246x138 pixels.

Use the attached reference photo of the subject as the basis for the portrait.
Maintain the exact facial features, hair, complexion, and identifiable
likeness with high fidelity. Do NOT alter, idealize, beautify, or stylize the
face. Keep the resemblance as close as possible to the reference photo.

Place the subject in a close-up portrait on the right side of the frame,
occupying about 60% of the composition, cropped from the chest up, body
slightly angled toward the text, head turned to camera.

Expression: resolute and alert, one eyebrow slightly raised, direct steady
gaze into the camera, mouth closed. Not smiling, not panicked, not stiff
corporate, not posed-for-LinkedIn. Natural focused intensity.

Background: solid saturated green (#39FF14), no elements, no gradient,
uniform.

Lighting: dramatic key light from the upper left, shallow depth of field,
subject in focus, background perfectly smooth, 85mm portrait lens feel.

Include the text "RUOTA LE CHIAVI" rendered prominently in the image as
bold condensed sans-serif ultra-heavy weight (Anton / Impact / Bebas Neue
style), black text (#000000) with no outline, positioned on the left side
vertically centered, filling approximately 40% of the frame width. Below it,
the word "RSA" in the same style and color, 1.5 times bigger, filling
approximately 45% of the frame width. The text must be perfectly legible,
crisp, integrated as part of the composition, not as watermark, every letter
rendered correctly.

Style: high-contrast YouTube thumbnail aesthetic, attention-grabbing in the
feed.

Avoid: circular portrait frames, dark blue cosmic backgrounds, multiple
faces, stiff corporate poses, garbled text, obituary aesthetic, altering
or beautifying the subject's facial features beyond what the reference
photo shows.
```

Se la prima generazione idealizza il volto, rilancia con: "the subject's facial features must match the reference photo exactly, do not change face shape, jawline, or eye spacing".

## Fallback post-production

Se dopo 3-4 tentativi il testo esce sporco:
1. Rigenera senza il blocco "Include the text".
2. Aggiungi `RUOTA LE CHIAVI` e `RSA` a mano in Canva / Figma / Photopea: Bebas Neue / Anton / Impact, nero, senza outline, sinistra centrato, 35-40% della larghezza.
3. Esporta PNG 1280×720 o 1920×1080.

## Verifica pre-upload

- [ ] Leggibile a 246×138px
- [ ] Volto almeno il 40% del frame
- [ ] Zero ritratti circolari, zero fondo blu scuro, zero numero episodio
- [ ] Ogni lettera del testo corretta
- [ ] Safe area bottom-right 20% libera (badge durata YT)
- [ ] File salvato in `/assets/images/episodes/ep83.png`
- [ ] Dimensioni 1280×720 minimo

---

# 4. Chapters YouTube

```
00:00 RSA: avete rotato le chiavi?
00:02 L'analisi di Filippo Valsorda
00:05 Store now, decrypt later: ruotare ogni settimana
00:12 GitHub: cosa si perde ruotando una chiave
00:17 Amodei: RSI e la richiesta di rallentare
00:24 Modelli interni più avanti dei rilasci
00:27 Ergo di Amazon: open weight da 1,1 trilioni
00:34 Qwen 4 35B: taglia e architettura
00:41 AI Video Generator: come nasce il video
00:47 Fine-tuning dei Loop Transformer
00:52 Discovery Loop: 1,2 miliardi per agenti in loop
00:56 Truss: contract e proof al posto della code review
1:05 MedGemma 2 e CellGemma di DeepMind
1:12 Modelli di traduzione Google e Pixelboard
1:14 Occhiali Samsung e saluti
```

15 capitoli per 1:16:10. Timestamp ±15s. Dopo l'ora il formato è `H:MM` (`1:05`, non `01:05`: YouTube leggerebbe `01:05` come un minuto e cinque). I capitoli a 00:27, 00:34, 00:52 e 00:56 cadono dentro un turno di uno speaker: nel post Jekyll il turno è spezzato dall'header e lo speaker viene ripetuto.

---

# 5. Descrizioni YouTube + Spotify + Tag YouTube

## 5.1 Descrizione YouTube

```
RSA e post-quantum: perché ruotare le chiavi ogni settimana. E poi Ergo di Amazon, 1,1 trilioni di parametri open weight.

La puntata parte dalla domanda del giorno: avete rotato le chiavi? Paolo racconta l'assessment fatto con Claude sulle sue chiavi e l'analisi pubblicata da Filippo Valsorda. Il punto che cambia prospettiva: qualcuno che cracca RSA con ore di calcolo è l'ultimo dei problemi, è molto più facile entrare da una delle tante finestre aperte e prendersi la chiave senza forzarla. Da qui una cadenza di rotazione in settimane e non in mesi, e il discorso sul traffico già salvato in attesa di essere decriptato. Tra le note pratiche: cosa si perde su GitHub ritirando la chiave con cui si firmavano i commit, e perché i token di breve durata restano preferibili all'autenticazione a chiave.

Poi l'RSI, il recursive self-improvement: la seconda parte del saggio di Amodei chiede di rallentare e propone di tenere l'ultimo modello di ogni laboratorio fuori dal self-improvement per mesi. Sullo stesso tema c'è Discovery Loop, la startup di Jeff Dean, Sanjay Ghemawat, Oriol Vinyals e Quoc Le: 1,2 miliardi di funding e uno swarm di 5000 agenti.

Sui modelli: Ergo di Amazon, mixture of experts da 1,1 trilioni con 55 miliardi di parametri attivi, che gira su TPU e sui chip di Amazon e punta all'AI enterprise; Qwen 4 35B, 3,8 miliardi attivi e un milione di token di contesto; i fine-tuning che accorciano il ragionamento dei loop transformer. E ancora Truss, il linguaggio in cui il reviewer umano controlla contract e proof invece del codice, MedGemma 2 e CellGemma di DeepMind, i modelli di traduzione di Google e il nuovo speech-to-text di Gboard.

00:00 RSA: avete rotato le chiavi?
00:02 L'analisi di Filippo Valsorda
00:05 Store now, decrypt later: ruotare ogni settimana
00:12 GitHub: cosa si perde ruotando una chiave
00:17 Amodei: RSI e la richiesta di rallentare
00:24 Modelli interni più avanti dei rilasci
00:27 Ergo di Amazon: open weight da 1,1 trilioni
00:34 Qwen 4 35B: taglia e architettura
00:41 AI Video Generator: come nasce il video
00:47 Fine-tuning dei Loop Transformer
00:52 Discovery Loop: 1,2 miliardi per agenti in loop
00:56 Truss: contract e proof al posto della code review
1:05 MedGemma 2 e CellGemma di DeepMind
1:12 Modelli di traduzione Google e Pixelboard
1:14 Occhiali Samsung e saluti

Versione audio su Spotify: https://open.spotify.com/episode/14mJM4ov8iQh65CXR5vfpS?utm_source=youtube&utm_medium=description&utm_campaign=ep83_drop
Sito e archivio puntate: https://risorseartificiali.com/?utm_source=youtube&utm_medium=description&utm_campaign=ep83_drop
LinkedIn: https://www.linkedin.com/company/risorseartificiali

Condotto da Stefano Maestri, Paolo Antinori e Alessio.
Se vi interessa l'AI Engineering raccontata da chi la costruisce, iscrivetevi al canale.

#83
```

Primi 125 char (snippet YT feed/search): "RSA e post-quantum: perché ruotare le chiavi ogni settimana. E poi Ergo di Amazon, 1,1 trilioni di parametri open weight." (122 char)

Lunghezza: circa 365 parole, capitoli inclusi.

## 5.2 Descrizione Spotify

```
Avete rotato le chiavi? RSA, post-quantum e la rotazione che serve davvero. Poi Ergo di Amazon, open weight da 1,1 trilioni.

Partiamo dall'assessment delle proprie chiavi e dall'analisi di Filippo Valsorda. Il cambio di prospettiva: che qualcuno cracci RSA con una macchina potente è il minore dei problemi, perché è molto più facile entrare da una delle tante finestre aperte e prendere la chiave senza forzarla. Da qui il consiglio di ruotare con frequenza di settimane, non di mesi, e la discussione su cosa si perde su GitHub quando si ritira una chiave di firma.

Poi l'RSI: Amodei chiede di rallentare, e c'è chi propone di impedire per mesi ai laboratori di usare l'ultimo modello per il self-improvement. Ci finisce dentro anche Discovery Loop, la startup di Jeff Dean con 1,2 miliardi di funding e uno swarm di 5000 agenti.

Sui modelli: Ergo di Amazon, mixture of experts da 1,1 trilioni che punta all'AI enterprise, e Qwen 4 35B, piccolissimo e con un milione di token di contesto. Ancora: i fine-tuning che accorciano il ragionamento dei loop transformer, il linguaggio Truss in cui si rivede contract e proof invece del codice, MedGemma 2 e CellGemma di DeepMind, i modelli di traduzione di Google e il nuovo speech-to-text di Gboard.

Con Stefano Maestri, Paolo Antinori e Alessio. Se il podcast ti interessa, seguici.

Versione video su YouTube: https://www.youtube.com/watch?v=d66ewqFtkqc?utm_source=spotify&utm_medium=description&utm_campaign=ep83_drop

#83
```

Primi 100 char (snippet Spotify): "Avete rotato le chiavi? RSA, post-quantum e la rotazione che serve davvero. Poi Ergo di Amazon," (86 char, poi la frase continua)

Lunghezza: circa 215 parole.

## 5.3 Tag YouTube custom

```
rsa, post quantum, chiavi rsa, rotazione chiavi, crittografia, amazon ergo, ergo, open weight, qwen 4, qwen 35b, loop transformer, self improvement, rsi, discovery loop, jeff dean, amodei, mixture of experts, medgemma, ai engineering, podcast tech italia
```

20 tag. Termini pescati dall'episodio: RSA, post-quantum, Valsorda, Amodei, RSI, Discovery Loop, Ergo, Qwen 4 35B, MedGemma.

---

# 6. YouTube Shorts script + Spotify Clip spec

## 6.1 YouTube Shorts script

**Segmento**: 04:35–05:38 (circa 60 s). Paolo, voce sola. Scelto perché è il momento che regge il titolo: la minaccia non è il cracking, è l'accesso.

**Trascrizione (parlato reale)**

```
Guarda, onestamente, quello è il minore dei problemi. Perché lì qualcuno deve prendere un computer abbastanza potente da cercare di fare i fatti tuoi. È più facile che qualcuno entri da una delle infinite finestre aperte che di sicuro hai nella tua posizione, vada nel tuo filesystem, ti rubi assolutamente tutto quello che vuole rubare, tra cui la tua chiave, che non deve craccare: se la prende proprio. E poi esce dalla porta e tu neanche te ne sei accorto.

E mi ha dato un cambio di prospettiva, devo dire la verità. Io cerco di stare attento alle faccende, ma fino a un certo punto, e sospetto che la maggior parte delle persone sia così. Se le grosse istituzioni si preoccupano che nessuno entri se non dalla porta, bene, ma nella mia rete di casa ci sono pure troppe porte, troppi spifferi, e forse è su quelli che mi dovrei concentrare, che non sulla chiave principale.
```

- **Hook 0-3s**: "quello è il minore dei problemi"
- **CTA (end card)**: puntata completa sul canale, link nel primo commento

**Testo overlay (viewer mute)**

- 0-3s: "IL MINORE DEI PROBLEMI"
- 12s: "QUALCUNO ENTRA DALLE FINESTRE APERTE"
- 30s: "SI PRENDE LA CHIAVE SENZA CRACCARLA"
- 45s: "TROPPE PORTE, TROPPI SPIFFERI"
- 57s: "PUNTATA COMPLETA NEL PRIMO COMMENTO"

**Descrizione Short**

```
Craccare RSA è l'ultimo dei problemi: molto più facile entrare da una finestra aperta e prendersi la chiave. Puntata completa: https://www.youtube.com/watch?v=d66ewqFtkqc?utm_source=youtube_short&utm_medium=description&utm_campaign=ep83_drop
```

**Commento fissato**

```
Puntata completa: https://www.youtube.com/watch?v=d66ewqFtkqc?utm_source=youtube_short&utm_medium=pinned&utm_campaign=ep83_drop
```

Publishing: sabato 2026-12-05, 13:30-14:00 Europe/Rome, stesso giorno del long-form. Schedulare entro venerdì sera. Feed Shorts e feed long-form sono separati: nessuna cannibalizzazione, il sync amplifica il momentum del primo giorno. I 5 Shorts Lun-Ven derivati da puntate passate restano una pipeline separata.

## 6.2 Spotify Clip spec

**Segmento**: 29:05–31:25 (circa 80 s). Stefano. **Complementare** allo Short: la lettura commerciale di Ergo invece della sicurezza.

**Trascrizione**

```
Però fermiamoci un attimo: l'ha rilasciato chi? Amazon. Di mestiere cosa fa? Vende cloud. Non vende computer, non è la Apple. Quindi a loro interessa che voi lo facciate girare sul vostro computer a casino, o preferiscono vendervi un po' di cloud? Fatevi questa domanda. Cioè, ognuno tira l'acqua al suo mulino. Però è significativo che Amazon esca con un modello grande e performante, perché i benchmark sono ottimi, sopra quelli di Kimi, quindi appena sotto i frontier model. Ha un costo nettamente più basso e soprattutto controllato. Cioè, voi ve lo tirate su sulla vostra istanza di AWS, che può stare in Europa, che ha tutte le garanzie che Amazon è già capace di darvi sul suo cloud. Poi possiamo discutere se ci accontentiamo di quelle garanzie o meno. Però oggettivamente AWS, insieme a Azure, è il cloud più usato dalle aziende enterprise: avere un modello performante che non richiede a voi di avere specifiche capacità del team per mantenerlo, tirarlo su, tirarlo giù, ma diventa un servizio AWS, però è vostro, e potrebbe diventare un bel piedino nella porta che Amazon mette per l'AI enterprise.
```

Se supera i 90 secondi, taglia da "Poi possiamo discutere" a "Però oggettivamente".

- **Testo overlay Spotify**: "Open weight, ma Amazon vende cloud"
- **Titolo clip**: "Ergo è open weight, ma Amazon vende cloud" (41 char)

Publishing: STESSO MOMENTO del drop (zero gap).

---

# 7. Post LinkedIn (host)

```
Sabato è uscita la puntata, e la domanda del giorno vale anche per chi non ci ascolta: avete rotato le chiavi?

Si parte da lì. Paolo ha fatto un assessment delle sue chiavi con Claude e ne è uscita una prospettiva che non avevo considerato. Il problema non è qualcuno che mette insieme abbastanza potenza di calcolo da craccare RSA. È qualcuno che entra da una delle tante finestre aperte, si prende la chiave dal filesystem ed esce senza aver forzato niente. Per questo ruotare con cadenza di settimane e non di mesi ha senso: accorci la finestra in cui una chiave rubata vale.

Da lì siamo passati all'RSI, con Amodei che chiede di rallentare e Discovery Loop che raccoglie 1,2 miliardi per fare self-improvement con swarm di 5000 agenti. Poi Ergo di Amazon, mixture of experts da 1,1 trilioni a pesi aperti: le dimensioni a parte, resta il fatto che chi lo ha rilasciato di mestiere vende cloud. In chiusura Qwen 4 35B, il linguaggio Truss con la proposta di rivedere contract e proof invece del codice, e MedGemma 2.

L'episodio completo è qui: https://www.youtube.com/watch?v=d66ewqFtkqc?utm_source=linkedin&utm_medium=post&utm_campaign=ep83_drop

#AIEngineering #RSA #PostQuantum #OpenWeight #LLM
```

Circa 185 parole.

Publishing hint: martedì 2026-12-08, 14:00 Europe/Rome. Link Spotify eventualmente nei commenti: https://open.spotify.com/episode/14mJM4ov8iQh65CXR5vfpS?utm_source=linkedin&utm_medium=comment&utm_campaign=ep83_drop

---

# 8. Sezione newsletter codiceartificiale

Modalità `bullet`, 37 parole (link esclusi), da inserire in intro.

```
- È uscita la puntata su RSA e post-quantum: perché ruotare le chiavi ogni settimana, a partire dall'analisi di Filippo Valsorda.
  Ascolta: https://www.youtube.com/watch?v=d66ewqFtkqc?utm_source=codiceartificiale&utm_medium=newsletter&utm_campaign=ep83_drop
- Poi Ergo di Amazon, open weight da 1,1 trilioni, e Discovery Loop di Jeff Dean.
  Ascolta: https://www.youtube.com/watch?v=d66ewqFtkqc?utm_source=codiceartificiale&utm_medium=newsletter&utm_campaign=ep83_drop
```

Publishing: nella prossima edizione regolare di codiceartificiale (no orario forzato).

---

# 9. Guest Launch Kit

Sezione omessa: non applicabile a episodi numerati.

---

# 10. Checklist Publishing

Il drop è sabato 2026-12-05: la fase pre-drop si comprime in venerdì 4/12.

## Pre-drop (venerdì 4/12)

- [ ] Genera la thumbnail dal prompt del cap. 3 e salvala in `/assets/images/episodes/ep83.png`
- [ ] Monta le frasi in sovraimpressione (cap. 2); se le overlay vanno masterizzate nel file, ricarica il video
- [ ] Commit + push di post Jekyll, promo file e thumbnail
- [ ] YouTube Studio: titolo (cap. 1), descrizione (cap. 5.1), capitoli (cap. 4), tag (cap. 5.3), thumbnail
- [ ] YouTube Studio: visibilità Programmata per 2026-12-05 13:00 Europe/Rome
- [ ] YouTube Studio: end screen + 5 card (cap. 13)
- [ ] Spotify for Creators: titolo + descrizione (cap. 5.2), publish 2026-12-05 13:00
- [ ] YouTube Shorts: schedula lo Short (cap. 6.1) per sabato 13:30-14:00
- [ ] codiceartificiale: inserisci i bullet del cap. 8 nella prossima edizione

## Drop (sabato 5/12)

- [ ] 13:00 long-form YouTube pubblico (automatico)
- [ ] 13:00 episodio Spotify pubblico (automatico)
- [ ] 13:00 Spotify Clip (cap. 6.2), subito
- [ ] 13:30-14:00 Short
- [ ] Prime 30 min: rendering thumbnail e CTR

## Post-drop

- [ ] Martedì 8/12 14:00: post LinkedIn (cap. 7)
- [ ] T+4-24h: Apple URL nel frontmatter Jekyll
- [ ] Prossima edizione `codiceartificiale`: bullet del cap. 8

## Monitoring

- [ ] T+7gg: CTR YT, retention, play Spotify rispetto allo storico, CTR di card ed end screen
- [ ] T+30gg: engagement cumulato, eventuale YT Studio Test & Compare con thumbnail alternativa

---

# 11. Link rapidi

- YT Studio deep-link al video: https://studio.youtube.com/video/d66ewqFtkqc/edit
- Spotify for Creators: https://creators.spotify.com
- Jekyll post path: `_posts/2026-12-05-rsa-e-post-quantum-perche-ruotare-le-chiavi-ogni-settimana.md`
- Thumbnail path: `/assets/images/episodes/ep83.png`
- LinkedIn company: https://www.linkedin.com/company/risorseartificiali
- Substack codiceartificiale: https://codiceartificiale.substack.com

---

# 12. Note operative

- **Apple URL**: il frontmatter Jekyll ha `# apple_episode_url:` commentato. Quando Apple Podcasts auto-pubblica via RSS (T+4-24h dal drop), estrai l'URL e decommenta il campo con un micro-commit separato.
- **Preservazione engagement history**: NON re-uploadare video/audio dopo il drop. Per correzioni di titolo/descrizione usa edit in-place su YT Studio e Spotify Creators per preservare le metriche accumulate.
- **UTM campaign**: tutti i link in questo file usano `ep83_drop` come campaign. Non modificarlo nelle pubblicazioni (altrimenti perdi attribution cross-piattaforma).
- **Frasi overlay**: le frasi del cap. 2 sono verbatim e ancorate al minuto. In fase di montaggio sovrapponi ogni frase intorno al timestamp indicato (±15s).
- **Short same-day**: lo Short esce lo stesso giorno del long-form (13:30-14:00), non il lunedì seguente.
- **Formato capitoli**: dopo l'ora usa `1:05` e non `01:05`, altrimenti YouTube interpreta il timestamp come un minuto.
- **Nomi dalla trascrizione automatica**: la trascrizione di questa puntata è più sporca del solito e alcuni nomi non si possono verificare dal repo. "Ergo" è confermato. Sono letture dedotte dal suono: "NSA" (nel transcript "NSI"), "PAT" ("path"), "KMS, AWS" ("KVS, AVS"), "ElevenLabs" ("i level labs"), "filesystem" ("FaceSystem"), "store now, decrypt later". Restano invece incerte le forme del transcript, usate così com'è: "Gameface", "Darkash", "Finite Loop", "Band", "tabelle Engram", "Alexis", "Mythos", "Exa Plus", "Pixelboard", il "set comune del training dei modelli" e il titolo del saggio di Amodei. Descrizioni e post evitano i termini incerti; nel post Jekyll ci sono. Ricontrollali prima di pubblicare.
- **Capitoli stimati**: 00:27, 00:34, 00:52, 00:56 e 1:05 cadono dentro turni lunghi e sono stimati. Gli altri sono ancorati a un cambio di speaker.
- **Thumbnail iteration**: se dopo 48h il CTR YT è sotto target, usa YT Studio Test & Compare per A/B test con una thumbnail alternativa (rigenera il prompt del cap. 3 variando palette/espressione).
- **Rilancio futuro**: se a T+90gg l'episodio sottoperforma, nuova thumbnail per numerati via `thumbnail-gen` v1.1.
- **Workflow tip**: la thumbnail è al cap. 3 (early nel flusso). Lancia in parallelo ChatGPT Image 2 (con foto reference) mentre completi il resto.

---

# 13. End screen + YT Cards (suggerito da youtube-cross-link v1.2)

<!-- Generato da .claude/skills/youtube-cross-link v1.2 il 2026-12-04.
     Cache canale: .claude/skills/youtube-cross-link/.cache/channel-videos.json (mtime 2026-12-04 14:46, 101 video).
     Episodio target: d66ewqFtkqc | "RSA e post-quantum: perché ruotare le chiavi ogni settimana" | drop 2026-12-05.
     Candidati pre-screened: 15 | Selezione finale: 1 end screen + 5 cards.
     Num capitolo 13 derivato automaticamente (max header # del promo file + 1).
     A differenza del drop 82, questa cache include view_count: lo score usa tutti e tre i termini
     (semantic 0.55, recency 0.25, views_log 0.20). Views al 2026-12-04; la puntata 82 è online da 7 giorni
     e i suoi numeri sono ancora bassi. -->

## End screen: 1 video (layout: Subscribe + Video)

| Campo | Valore |
|---|---|
| Titolo target | Ave Claude, morituri te salutant |
| YT ID | IpxZ7u5Z1GQ |
| Durata | 1:13:52 |
| Views (al 2026-12-04) | 927 |
| Pubblicato | 2026-09-19 |
| URL | https://www.youtube.com/watch?v=IpxZ7u5Z1GQ |

**Razionale**

Questa puntata torna tre volte sullo stesso tema: Amodei che chiede di rallentare (00:17), l'RSI e i modelli interni più avanti dei rilasci (00:24), lo swarm di 5000 agenti di Discovery Loop (00:52). La puntata 72 ci passa sopra per intero, con tre capitoli dedicati: al min 09:56 "Recursive self-improvement: modelli che migliorano se stessi", al 12:04 "Ralentare per paura o per business? E la mossa del CERN", al 17:54 "I tre trend: RL, harness e agent swarm". Score 0.845 (semantic 0.85, recency 0.75, views 0.95). È a pari merito con la puntata 82 (0.848), che però era la puntata della settimana scorsa e va bene come card a 00:47: come end screen vince la 72, che ha anche più del doppio delle views.

**Setup in YT Studio** (circa 90 secondi)

1. YT Studio → Contenuti → seleziona il video corrente → Editor → Schermata finale
2. Aggiungi elemento → Iscriviti (canale Risorse Artificiali)
3. Aggiungi elemento → Video → Video specifico → incolla l'URL sopra
4. Layout "Iscriviti + 1 video", negli ultimi 20 secondi del video corrente (da 1:15:50 alla fine)
5. Salva

---

## YT Cards: 5 card a timestamp del video corrente

### Card 1 — Mostra al min `00:05`

| Campo | Valore |
|---|---|
| Linka video | L'AI fa 10 scoperte matematiche in una settimana |
| YT ID target | YXGBwrwfpkU |
| URL | https://www.youtube.com/watch?v=YXGBwrwfpkU |
| Tema della card | sicurezza AI |
| Custom message | Security AI, puntata 66 |
| Teaser text | Breach, zero-day e responsabilità |

**Razionale**: al min 00:05 parte il discorso su RSA meno sicuro, Claude e l'ipotesi di Riemann, traffico già salvato in attesa di essere decriptato. Nell'episodio 66 al min 15:04 c'è "Security AI: breach, zero-day e responsabilità penale" e al 03:12 la matematica verificabile come dominio di allenamento. Score 0.732 (semantic 0.74, recency 0.64, views 0.83).

### Card 2 — Mostra al min `00:17`

| Campo | Valore |
|---|---|
| Linka video | Dovevano rallentare: Opus 5.5, GPT6 e JEV |
| YT ID target | OjpDh29C_zc |
| URL | https://www.youtube.com/watch?v=OjpDh29C_zc |
| Tema della card | laboratori e rallentamento |
| Custom message | Dovevano rallentare, puntata 73 |
| Teaser text | Il rallentamento che non c'è |

**Razionale**: al min 00:17 Amodei chiede di rallentare e nello stesso momento i lab escono ogni due settimane. L'episodio 73 apre esattamente su questo, al min 00:00 "Opus 5.5, GPT6 e JEV: che strano rallentamento", e al 12:54 torna sui loop infiniti. Score 0.780 (semantic 0.74, recency 0.77, views 0.91).

### Card 3 — Mostra al min `00:34`

| Campo | Valore |
|---|---|
| Linka video | Open weight con l'asterisco: cosa Qwen non ha rilasciato |
| YT ID target | Fv1Uf-TksLM |
| URL | https://www.youtube.com/watch?v=Fv1Uf-TksLM |
| Tema della card | Qwen open weight |
| Custom message | Qwen open weight, puntata 67 |
| Teaser text | Cosa Qwen non ha rilasciato |

**Razionale**: al min 00:34 Alessio racconta Qwen 4 35B e quali tagli Qwen rilascia a pesi aperti. L'episodio 67 al min 00:00 è "Sondaggio ascoltatori e Qwen 3.8 senza Max" e chiude al 1:07:37 su "La fine dei modelli open? Al contrario". Score 0.708 (semantic 0.70, recency 0.65, views 0.80). La puntata 70 ha uno score più alto (0.735) per il capitolo 43:18 su Qwen 3.8 Flash Next, ma è già stata card la settimana scorsa e ha per titolo i benchmark: qui serve un titolo che dica Qwen.

### Card 4 — Mostra al min `00:47`

| Campo | Valore |
|---|---|
| Linka video | Full Self-Driving di Tesla in Italia: world model in locale |
| YT ID target | 23Ul0jd56B8 |
| URL | https://www.youtube.com/watch?v=23Ul0jd56B8 |
| Tema della card | Loop Transformer |
| Custom message | Loop Transformer, puntata 82 |
| Teaser text | Come funziona un loop transformer |

**Razionale**: al min 00:47 si parla di fine-tuning dei modelli loop per accorciare il ragionamento, e a 00:41 di AI Video Generator. La puntata 82 al min 48:40 ha "Loop Transformer: dalla ricerca a GLM e Inkling", al 54:30 come si addestra un loop e al 39:34 "GLM 5.4: video in stile 3Blue1Brown da un articolo". Score 0.848 (semantic 0.80, recency 0.97, views 0.82).

### Card 5 — Mostra al min `00:56`

| Campo | Valore |
|---|---|
| Linka video | AI code review e altri cambiamenti nei nostri workflow |
| YT ID target | EIyz3vMiLKU |
| URL | https://www.youtube.com/watch?v=EIyz3vMiLKU |
| Tema della card | code review nell'era AI |
| Custom message | AI code review, puntata 71 |
| Teaser text | Code review nell'era AI |

**Razionale**: al min 00:56 Truss propone di rivedere contract e proof invece del codice. L'episodio 71 è la Q&A sulla code review: al min 00:00 "Q&A speciale: code review con le skill", al 07:54 le review automatiche, al 1:04:13 "Review e collo di bottiglia nell'era AI". Score 0.751 (semantic 0.70, recency 0.73, views 0.92).

---

## Setup in YT Studio (card, circa 5 minuti)

1. YT Studio → Contenuti → video corrente → Editor → Schede
2. Per ogni card:
   a. "Aggiungi scheda" → tipo "Video" → incolla l'URL del video target
   b. Imposta "Mostra scheda a" al timestamp indicato
   c. Compila messaggio personalizzato e testo del teaser dai campi della tabella
3. Aggiungi tutte e 5 in una sessione, poi salva una sola volta
4. Verifica: riproduci il video ai timestamp delle card e controlla il teaser

## Distribuzione timestamp lungo l'episodio

Durata totale 1:16:10.

| Card | Timestamp | Posizione relativa |
|---|---|---|
| Card 1 | 00:05 | 7% |
| Card 2 | 00:17 | 22% |
| Card 3 | 00:34 | 45% |
| Card 4 | 00:47 | 62% |
| Card 5 | 00:56 | 74% |

Nessun cluster: il gap minimo è tra Card 4 e Card 5 (9 minuti). Negli ultimi 20 minuti non c'è nessuna card: la chiusura è occupata dall'end screen.

## Score breakdown

| Video | Score finale | Semantic | Recency | Views (log) | Note |
|---|---|---|---|---|---|
| Full Self-Driving di Tesla in Italia | 0.848 | 0.80 | 0.97 | 0.82 | tema: Loop Transformer, card 4 |
| Ave Claude, morituri te salutant | 0.845 | 0.85 | 0.75 | 0.95 | end screen |
| L'AI ha patchato un LLM | 0.790 | 0.70 | 0.90 | 0.90 | tema: self-improvement, non selezionata |
| Dovevano rallentare | 0.780 | 0.74 | 0.77 | 0.91 | tema: rallentamento, card 2 |
| Non esisterà più il software | 0.771 | 0.68 | 0.83 | 0.95 | tema: Git riscritto per gli agenti, non selezionata |
| AI code review e altri cambiamenti | 0.751 | 0.70 | 0.73 | 0.92 | tema: code review, card 5 |
| 99,9% nel benchmark, 61 nell'indice | 0.735 | 0.66 | 0.71 | 0.98 | tema: Qwen 3.8 Flash Next, alternativa alla card 3 |
| Modelli frontiera ogni 2 settimane | 0.733 | 0.62 | 0.88 | 0.87 | tema: release frequenti, non selezionata |
| L'AI fa 10 scoperte matematiche | 0.732 | 0.74 | 0.64 | 0.83 | tema: sicurezza AI, card 1 |
| Open weight con l'asterisco | 0.708 | 0.70 | 0.65 | 0.80 | tema: Qwen, card 3 |
| Bannato da GLM | 0.698 | 0.60 | 0.67 | 1.00 | tema: Qwen 3.8 27B, non selezionata |
| Non descrivi più le immagini | 0.683 | 0.52 | 0.85 | 0.92 | tema: PR review, non selezionata |
| Open weight americano e Kimi K3 | 0.645 | 0.60 | 0.59 | 0.84 | tema: Kimi e open weight, non selezionata |
| L'AGI personale è già in vendita | 0.645 | 0.48 | 0.79 | 0.92 | tema: occhiali, non selezionata |
| Inferenza europea e zero log (intervista) | 0.597 | 0.55 | 0.58 | 0.75 | tema: open weight in Europa, non selezionata |

Pesi: semantic 0.55, recency 0.25 (half-life 6 mesi), views 0.20 (log su massimo canale di 1.300). Views dalla cache yt-dlp al 2026-12-04. Le 5 card coprono 5 temi diversi; "L'AI ha patchato un LLM" (47:43, Anthropic self-improving) e "Non esisterà più il software" (41:44, Anthropic smantella Git) sono le prime alternative se vuoi sostituire una card. Tutti e sei i video selezionati sono puntate numerate.

## Note operative

- **Cards visibili** su mobile e desktop: il teaser appare per pochi secondi al timestamp, poi resta l'icona "i" fino a fine video.
- **End screen**: lascia 15-20 secondi finali con outro pulito.
- **Misurazione**: YT Studio → Analytics → Coinvolgimento → "Schermate finali" e "Schede". CTR card sopra il 2% buono, sopra il 4% ottimo.
- **Cache canale**: valida fino al 2026-12-09.
- **Video fuori dai candidati**: sul canale c'è "Loop Transformer: More depth without more parameters" (YT ID 9Xv54_Q9Nhs, 11:33), non ha un post Jekyll quindi non entra tra i candidati, ma è il collegamento più diretto al capitolo 00:47 se vuoi aggiungerlo a mano in descrizione.
