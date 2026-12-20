# Campagna prima LIVE — giovedì 17 dicembre 2026, ore 21:00

> File consolidato con TUTTI i deliverable della campagna teaser.
> Generato il 2026-12-11. Campaign identifier: `live_dic2026`
> Formato live: puntata registrata dal vivo + Q&A della chat. La registrazione diventa la prossima puntata del podcast.

---

## Cheat sheet

| Campo              | Valore                                                            |
| ------------------ | ----------------------------------------------------------------- |
| Evento             | Prima LIVE di Risorse Artificiali                                 |
| Data e ora         | Giovedì 17 dicembre 2026, ore 21:00 Europe/Rome                   |
| Piattaforme        | YouTube Live + LinkedIn Live, simultanee                          |
| Format             | Puntata dal vivo + domande della chat in diretta                  |
| Esito              | La registrazione diventa la prossima puntata (nessun montaggio)   |
| Campaign UTM       | `live_dic2026`                                                    |
| Asset grafici      | Hero 1:1, Countdown 1:1 (edit giornaliero), Cover evento 16:9     |
| File post          | Tutti i testi pronti copia-incolla in questo file (sez. 5)        |

---

## 1. Concept: calendario dell'avvento da 7 porte

La campagna dura 7 giorni (11-17 dicembre) e cavalca il periodo natalizio: un
calendario dell'avvento ridotto, una porta al giorno. Dietro l'ultima porta
c'è la live.

- **Costante in OGNI post**: data e ora della live, sia nell'immagine (striscia
  oro in basso) sia nel testo. Chi vede un solo post sa comunque quando c'è.
- **Numerazione porte**: il 12 dicembre si apre la porta 1, il 17 la porta 7.
  La porta 7 è la live.
- **Meccanica di engagement**: le domande per la diretta si raccolgono nei
  commenti dei post LinkedIn (lun e mer): doppio valore, feed della domanda e
  contenuto della puntata.
- **Perché funziona**: la prima live è già una notizia per chi segue il
  podcast; il calendario dà un motivo diverso ogni giorno senza dover
  svelare il tema, e l'assenza di montaggio è la promessa ripetuta.

---

## 2. Setup da fare SUBITO (lunedì 15, in ogni caso entro il 16)

- [ ] **Evento LinkedIn**: crearlo con la cover 16:9 (prompt 3) e inviare gli
  inviti. Gli iscritti ricevono promemoria automatici di LinkedIn.
- [ ] **YouTube "Live in arrivo"**: programmare la diretta con titolo,
  descrizione e cover 16:9. Gli iscritti al canale possono attivare il
  promemoria subito e YouTube notifica automaticamente all'avvio.
  Titolo suggerito: `Risorse Artificiali: prima LIVE, puntata dal vivo con le vostre domande`
- [ ] **Verifica accesso LinkedIn Live**: va attivato in anticipo sulla pagina
  o sul profilo. Se non è già attivo, fare subito la richiesta.
- [ ] **Test tecnico dual streaming** (YouTube + LinkedIn, es. Restream o OBS
  con due destinazioni RTMP): entro martedì 16, non giovedì sera.

Link da usare in tutti i post: l'URL dell'evento LinkedIn nei post LinkedIn,
l'URL della "Live in arrivo" nei post YouTube. Un link solo per post, con
`?utm_source=...&utm_campaign=live_dic2026` dove possibile.

---

## 3. Asset grafici e prompt ChatGPT Image 2

Allega SEMPRE la foto di gruppo dei tre conduttori come reference. Usa una
foto frontale, ben illuminata, con tutti e tre i volti nitidi. Tutte le
generazioni e tutti gli edit vanno fatti nella STESSA conversazione di
ChatGPT: è il modo più affidabile per tenere coerenti volti e stile.

**Nota di onestà**: la fedeltà dei volti con 3 persone in una reference è la
parte più delicata. Genera 3-4 varianti dell'hero e scegli quella con i volti
più riconoscibili; da lì in poi fai solo edit di quella immagine nella stessa
chat, così i volti approvati non cambiano.

### 3.1 Hero (1:1, per l'annuncio)

```
Create a square 1:1 image for a social media post, photorealistic, warm and playful, high contrast.

Scene: the three men from the attached reference photo. Keep their faces, hairstyles and beards exactly as in the photo: same faces, no beautification, no age change. They stand behind a big wooden advent calendar cabinet that has exactly 7 numbered doors (numbers 1 to 7), all closed. The man in the middle points at door number 7 with a wide grin. The other two lean in toward the camera with excited, surprised expressions. On the table in front of them: two or three professional podcast microphones. Cozy recording studio with Christmas string lights, small red and gold decorations, soft bokeh lights in the background.

Color palette: warm saturated red (#E63946) and gold (#FFC700) accents, festive but bright, NOT dark, NOT blue.

Text integrated in the image, all crisp and properly kerned:
- Top center, small: "RISORSE ARTIFICIALI" in bold sans-serif, white with a subtle dark outline.
- Left side, big: "PRIMA LIVE" in ultra-bold heavy display font, white with a thick black outline, filling about 35% of the frame width.
- Bottom edge, on a solid gold banner strip: "GIOVEDÌ 17 DICEMBRE ORE 21:00" in bold rounded sans-serif, dark text.

Style: lively group scene, like a movie poster for a comedy, attention-grabbing in a feed.
Avoid: circular portrait frames, dark or blue backgrounds, static webcam row poses, stiff corporate expressions, garbled text, extra people beyond the three men in the reference.
```

### 3.2 Countdown (1:1, edit giornaliero nella stessa chat)

Dopo l'hero approvato, ogni giorno manda questo edit cambiando i due valori
(porte aperte e testo banner). Mappa dei giorni:

| Data            | Porte aperte | Testo banner          |
| --------------- | ------------ | --------------------- |
| Ven 12 dic      | 1-2          | "MANCANO 5 GIORNI"    |
| Dom 13 dic      | 1-3          | "MANCANO 4 GIORNI"    |
| Lun 14 dic      | 1-4          | "MANCANO 3 GIORNI"    |
| Mar 15 dic      | 1-5          | "MANCANO 2 GIORNI"    |
| Mer 16 dic      | 1-6          | "DOMANI ORE 21:00"    |
| Gio 17 dic      | 1-6          | "STANOTTE ORE 21:00"  |

```
Same scene, same people, same style.
Open doors 1 to 4 of the advent calendar: behind them there is warm golden light.
Door number 7 stays closed and gets a soft glowing outline, as if something bright is about to come out.
The three men look more excited than before, leaning slightly toward door number 7.
Change the gold bottom banner text to: "MANCANO 3 GIORNI"
```

### 3.3 Cover evento (16:9, per YouTube "Live in arrivo" + evento LinkedIn)

Da generare una volta, resta fissa per tutta la settimana sulle pagine evento.

```
Create a 16:9 image (1920x1080) for a live stream event cover, photorealistic, warm and playful, high contrast.

Scene: the three men from the attached reference photo. Keep their faces, hairstyles and beards exactly as in the photo: same faces, no beautification. Door number 7 of the big wooden advent calendar is wide open, pouring warm golden light across the scene. The three men stand beside it gesturing "come in" toward the open door, laughing, mid-gesture, nothing stiff. Podcast microphones on stands next to them. Cozy studio with Christmas string lights, red and gold decorations, soft bokeh.

Color palette: warm saturated red (#E63946) and gold (#FFC700), bright, NOT dark, NOT blue.

Text integrated in the image, all crisp and properly kerned:
- Top left, small: "RISORSE ARTIFICIALI" in bold sans-serif, white with a subtle dark outline.
- Right half, big on two lines: first line "PRIMA LIVE", second line "17 DICEMBRE ORE 21:00", in ultra-bold heavy display font, white with a thick black outline.
- Leave the bottom-right 20% of the frame clear of text and important elements.

Style: energetic, like a poster announcing a show.
Avoid: circular frames, dark blue backgrounds, static posed rows, garbled text, extra people.
```

### 3.4 Fallback testo

Se dopo 3-4 tentativi il testo esce con lettere sbagliate: rigenera
l'immagine SENZA il blocco "Text integrated in the image" e aggiungi il testo
in Canva:

- `PRIMA LIVE` / `17 DICEMBRE ORE 21:00` / `MANCANO X GIORNI`
- Font: stile Anton o Bebas Neue (bold condensed), bianco con outline nero spesso
- Posizioni: come descritto nei prompt

---

## 4. Calendario post

Orari Europe/Rome. LinkedIn rende al mattino 8:30-10:00 (mar-gio il top;
il venerdì 11 si usa comunque perché il conto alla rovescia parte oggi).
YouTube Community rende la sera 18:00-21:00. Chi posta resta 30 minuti sui
commenti: i primi 60-90 minuti decidono la reach.

| Data         | Ora       | Canale          | Contenuto                        | Asset                     |
| ------------ | --------- | --------------- | -------------------------------- | ------------------------- |
| Ven 11 dic   | 8:30      | LinkedIn        | Annuncio calendario (P1)         | Hero 1:1                  |
| Ven 11 dic   | entro sera| Ops             | Evento LinkedIn + YT "Live in arrivo" | Cover 16:9           |
| Ven 11 dic   | 19:00     | YT Community    | Annuncio breve (P2)              | Hero 1:1                  |
| Sab 12 dic   | 18:00     | YT Community    | Sondaggio (P3)                   | nessuno                   |
| Dom 13 dic   | 19:00     | LinkedIn + YT Community | Porta 3 (P4)              | Countdown "MANCANO 4"     |
| Lun 14 dic   | 8:30      | LinkedIn        | Porta 4 + raccolta domande (P5)  | Countdown "MANCANO 3"     |
| Lun 14 dic   | 19:00     | YT Community    | Porta 4 breve (P6)               | Countdown "MANCANO 3"     |
| Mar 15 dic   | 8:30      | LinkedIn        | Porta 5 (P7)                     | Countdown "MANCANO 2"     |
| Mar 15 dic   | 19:00     | YT Community    | Porta 5 breve (P8)               | Countdown "MANCANO 2"     |
| Mer 16 dic   | 8:30      | LinkedIn        | Ultima chiamata domande (P9)     | Countdown "DOMANI"        |
| Mer 16 dic   | 19:00     | YT Community    | "Domani" (P10)                   | Countdown "DOMANI"        |
| Gio 17 dic   | 8:30      | LinkedIn + YT   | "Oggi" (P11)                     | Countdown "STANOTTE"      |
| Gio 17 dic   | 20:00     | LinkedIn + YT   | "Manca un'ora" (P12)             | testo, link diretto       |
| Ven 18 dic   | 9:00      | LinkedIn        | Ringraziamento + replay (P13)    | screenshot dalla live     |

**Amplificazione (il leva più grande)**: ogni post LinkedIn viene repostato
dai profili personali dei tre conduttori entro 15-30 minuti, ognuno con una
riga propria di commento. I profili personali portano più reach della pagina.

**Shorts**: il budget settimanale (5 Lun-Ven + 1 drop day) resta. Questa
settimana non c'è drop long-form: uno dei 5 Short derivati può diventare un
teaser della live (15 sec, countdown + data) da schedulare tra mar 15 e gio 17.

---

## 5. Testi dei post

### P1 - LinkedIn annuncio (ven 11, 8:30)

```
7 porte. Dietro l'ultima c'è la nostra prima LIVE.

Mai fatto una diretta. Mai registrato una puntata senza montaggio. Giovedì 17 dicembre alle 21:00 lo facciamo: puntata dal vivo su YouTube e LinkedIn, con le vostre domande in chat.

Il calendario dell'avvento parte oggi: ogni giorno si apre una porta.

L'evento lo trovate qui, un "partecipo" ci aiuta più di un like:
[link evento]

E lasciate la prima domanda nei commenti: giovedì la leggiamo in diretta.
```

### P2 - YT Community annuncio (ven 11, 19:00)

```
Per la prima volta andiamo in diretta: puntata registrata dal vivo, zero montaggio, e le domande le scrivete voi in chat.

Giovedì 17 dicembre, ore 21:00. Promemoria qui:
[link live in arrivo]
```

### P3 - YT Community sondaggio (sab 12, 18:00)

```
Giovedì alle 21:00 si apre l'ultima porta e la puntata va in diretta.
Se in chat arrivano tre domande e il tempo basta per due, chi la deve cedere?
```

Opzioni sondaggio: `Stefano` / `Paolo` / `Alessio` / `Nessuno: raddoppiamo la live`

### P4 - Porta 3 (dom 13, 19:00, LinkedIn + YT Community)

```
Porta 3. Dietro: la prima volta che non possiamo correggere niente.

84 puntate, e in tutte il montaggio ha sistemato i nostri errori. Giovedì 17 dicembre alle 21:00 il montaggio non esiste: puntata dal vivo su YouTube e LinkedIn, e quello che succede resta nell'episodio.

Le domande della chat diventano la puntata: il contenuto lo scrivete voi.

LinkedIn: iscrivetevi all'evento e lasciate una domanda nei commenti, che poi ve la facciamo: [link evento]
YouTube: attivate il promemoria: [link live in arrivo]
```

### P5 - LinkedIn porta 4 + raccolta domande (lun 14, 8:30)

```
Porta 4. Dietro: le vostre domande.

Giovedì 17 dicembre alle 21:00 registriamo la puntata davanti a voi, per la prima volta. Niente ritagli in post-produzione: se facciamo una figura, resta.

Lasciate nei commenti la domanda che volete vedere risposta in diretta: la scegliamo da lì. E il "partecipo" all'evento vi porta il promemoria in agenda.
[link evento]
```

### P6 - YT Community porta 4 breve (lun 14, 19:00)

```
Porta 4 del calendario: le vostre domande.

Giovedì 17 dicembre ore 21:00, puntata dal vivo senza montaggio. Lasciate le domande nei commenti qui, giovedì le leggiamo in diretta. E attivate il promemoria.
[link live in arrivo]
```

### P7 - LinkedIn porta 5 (mar 15, 8:30)

```
Porta 5. Dietro: la chat.

Un podcast si ascolta. Una diretta si subisce: tre conduttori, nessun montaggio, e le domande arrivano più veloci di quanto rispondiamo.

Mettete alla prova la chat di giovedì 17 dicembre, ore 21:00: lasciate nei commenti la domanda più difficile che avete, e partecipate all'evento per avere il promemoria.
[link evento]
```

### P8 - YT Community porta 5 breve (mar 15, 19:00)

```
La porta di oggi nasconde un problema: giovedì alle 21:00 rispondiamo in diretta più veloci di quanto scrivete voi. Verifichiamo? Attivate il promemoria.
[link live in arrivo]
```

### P9 - LinkedIn ultima chiamata domande (mer 16, 8:30)

```
Domani alle 21:00 si apre l'ultima porta.

La prossima puntata la registreremo con voi: le domande della chat entrano nell'episodio e chi c'è lo sente prima di tutti gli altri.

Ultima chance per lasciare le vostre domande nei commenti. E se non avete ancora premiato "partecipo", fatelo ora: LinkedIn vi ricorda l'orario al posto nostro.
[link evento]
```

### P10 - YT Community "domani" (mer 16, 19:00)

```
Domani, giovedì 17 dicembre alle 21:00: prima diretta della storia del podcast. Domande in chat, zero montaggio. Se non l'avete ancora fatto, attivate ora il promemoria.
[link live in arrivo]
```

### P11 - "Oggi" (gio 17, 8:30, LinkedIn + YT Community)

```
Oggi si apre l'ultima porta.

Alle 21:00 siamo in diretta su YouTube e LinkedIn: puntata dal vivo, le vostre domande, nessuna scappatoia in montaggio. Entrate con qualche minuto di anticipo e lasciate la prima domanda in chat.
[link]
```

### P12 - "Manca un'ora" (gio 17, 20:00, entrambi)

```
Manca un'ora. Alle 21:00 andiamo in diretta, la prima volta davvero:
[link]
La chat è già aperta: entrate ora, che la puntata la fate voi.
```

### P13 - Chiusura (ven 18, 9:00, LinkedIn)

```
Porta 7 aperta.

Grazie a chi è stato con noi nella prima diretta: la puntata esce come episodio con tutto quello che è successo, errori inclusi.

Replay qui: [link replay]
E se volete una seconda diretta, ditecelo nei commenti: leggiamo tutto.
```

---

## 6. Checklist operativa

- [ ] Ven 11: post P1 LinkedIn + P2 Community, foto reference pronta per ChatGPT
- [ ] Entro lun 14: evento LinkedIn + YouTube "Live in arrivo" pubblicati con cover 16:9
- [ ] Entro lun 14: verifica accesso LinkedIn Live + test dual streaming
- [ ] Tutti i giorni: repost personale entro 15-30 min dal post LinkedIn
- [ ] Lun 14 e mer 16: salvare le domande dai commenti in una lista per la diretta
- [ ] Gio 17: usare la lista domande come scaffale della chat
- [ ] Ven 18: post P13 con replay + primo clip Shorts dalla live
