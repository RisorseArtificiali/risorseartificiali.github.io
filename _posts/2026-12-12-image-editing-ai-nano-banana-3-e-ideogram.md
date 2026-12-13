---
title: "Image Editing AI: Nano Banana 3 e Ideogram"
date: 2026-12-12
layout: episode
author_profile: true

episode_number: 84
episode_type: numerato
youtube_id: oQWP8SrtM8k
description: >-
  Nano Banana 3 non è più generazione immagini: è un tool di image editing
  completo. E Ideogram 4.6 open weight fa lo stesso, in locale.
spotify_episode_id: 3t2Kryfj8GKMZiefxWTtkb
# apple_episode_url: da aggiungere post-publish Apple (T+4-24h)
duration: PT1H9M

header:
  og_image: /assets/images/episodes/ep84.png

categories:
  - Puntate
tags:
  - nano-banana-3
  - image-editing
  - ideogram
  - world-model
  - ai-engineering
  - open-weight
---

## **[00:00] Intro: Nano Banana 3 e la live del 17**

**Stefano**

> Ciao Alessio, ciao Paolo, ciao a tutti e tutte quelli che ci ascoltano. No, perché quelli che ci ascoltano sono tanti, è pazzesco. Dopo vi faccio vedere, è uscita la roba di Spotify for Creators, come avete il rap dell'anno da ascoltatori, c'è il rap anche dai Creators. Dopo vi faccio vedere un paio di pagine perché io ero commossa alle lacrime.
>
> Ma a parte questo parliamo di tantissime cose, dopo ve le dico di cosa parliamo, ma soprattutto vi accontentiamo. Live, attenzione live, appena annunciata su LinkedIn e su YouTube, l'avrete già vista ieri. Ma live, giovedì 17 alle 21, registrate la puntata con noi, perché poi diventa anche la puntata del sabato, non pensiate che facciamo una doppietta che mi sembra eccessivo.
>
> Quindi registrate la puntata con noi. Cosa potete fare? Potete farci le domande. Potete farci le domande. Noi possiamo non rispondervi e ignorarvi perché le domande sono soltanto sulla chat. Quindi faremo finta di non vederle se sono troppo imbarazzanti. Però ci proviamo a rispondervi. Magari qualcuno salta dentro. Qualche ospite solito che ci ascolta sempre, che mi ha scritto in questi giorni, ti ascolto sempre, mi ha fatto vedere il suo rap. Grazie, grazie, grazie.
>
> È più di uno, attenzione. Venite alla live che magari saltate dentro con noi, così all'improvviso, senza provviso, non ve lo diciamo prima. E giuro che non lo diciamo per gli altri ascoltatori. No, ma parliamo di un sacco di cose, parliamo di tante cose oggi.
>
> Guarda, Paolo che scuote la testa perché è colpito dalla bellezza dell'immagine che ha usato di copertina.
>
> Non è chiaro che siano le tre persone nella copertina, delle persone generate vagamente a partire dalle nostre immagini. L'ho lasciata così brutale proprio, ma evoluta.

**Paolo Antinori**

> Terribile, sembra una roba da Rai 1, dai fatti vostri, questa roba così, è davvero terribile proprio, mi fa sentire vecchio.

**Stefano**

> No, ma sai che nel prompt, che non l'ho scritto io, però l'ha scritto un altro modello, citava proprio come i giochi a premi della tv italiana, quindi ci hai preso.
>
> Ottimo! Però da noi non c'è nessun premio, veniteci, ascoltate, basta. Anzi, se volete voi premiare noi io devo comprare un computer nuovo, sappiate così.

## **[03:30] Atlas: world model Transformer + diffusion**

**Stefano**

> Allora dai, a parte tutto lo sketch reale, lo facciamo davvero. Però parliamo di un sacco di cose oggi: modelli di immagini famosi che cominciano con Nando e finiscono con Banana, sia meno famosi e open ma super interessanti di cui ci voglio parlare Alessio. Poi ci sono notizie varie da Trump e non Trump, modelli nuovi anche open tipo Minimax M4 di cui non abbiamo parlato ancora.
>
> E poi altre cose, ma partiamo da un'altra cosa così veloce. È uscito Atlas. Cos'è Atlas? Intanto per chi? I nostri ascoltatori, quelli veri lo sanno già perché hanno visto il video generato che abbiamo pubblicato venerdì con il riassunto del paper di Atlas. E l'ho pubblicato perché è molto interessante, è un world model.
>
> E l'ho pubblicato per due motivi: intanto perché nel video per chi non sa cosa sono i world model si capisce cos'è un world model per davvero, ma è molto interessante perché usa delle tecniche leggermente diverse dal passato per fare la generazione del mondo. World model l'abbiamo detto, no? Volta che cos'è? Questa generazione di mondi 3D per prevedere la realtà. Abbiamo fatto vedere parlando di Tesla, no Ale, come faceva a vedere la ricostruzione, come in qualche modo anticipava il tipo in bicicletta che passava davanti, se ricordo bene.

**Alessio**

> Ci sei esatto.

**Stefano**

> Ecco, quello che fa Atlas è molto interessante perché, a differenza dei world model precedenti che hanno architetture completamente proprietarie, questo mette insieme quella architettura proprietaria con due cose ben note del mondo AI moderno, cioè il Large Language Model, o meglio il Transformer, e il Diffusion Model. Quindi l'idea qual è?
>
> Loro gli danno una serie di immagini chiave prese da telecamere, messe in posizioni diverse nella stanza o intorno alla macchina, se vogliamo. Sulla base di questi keyframe generano i frame intermedi tra uno e l'altro, quindi la visione, se tu ti guardi attorno o ti giri attorno, con diffusion model. Ma questi diffusion model trattano i singoli frame non esattamente proprio i frame che vedi, ma i frame chiave che poi vengono usati per generare il mondo. Io ho nord, sud, ovest, est come frame dati dalla telecamera. In mezzo vengono generati un certo numero di frame chiavi tra ovest e nord, per esempio, 4-5. E questi vengono generati attraverso una tecnica come se fossero dei token. Cioè ogni frame è il prossimo token nella modalità LLM. Ogni frame viene generato con un diffusion model. Quindi vedo l'evoluzione.

**Alessio**

> Sì, e il frame prima ti condiziona al prossimo che generi.

**Stefano**

> Il frame prima ti condiziona il prossimo che generi. Allora adesso non vado nel dettaglio adesso perché appunto c'è un video di quasi 20 minuti che è generato come avevamo già generato un altro, in cui pronuncio malissimo lei perché la mia voce è colonata ma a parte... e non riesco a metterla a posto questa cosa da lei, ve lo dico, ci ho provato, non c'è verso con il modello locale che uso, vediamo se prima o poi migliora.
>
> Però non mi addentro, però l'idea insomma è interessante. A me la cosa che è piaciuta di più è che si cominciano ad applicare architetture diverse dall'idea di Transformer, non più soltanto con... in realtà si sono già viste, nel senso che la varia generazione di video era fatta più o meno così, però qua, live, usano un modello a caso, Qwen credo... quello 35 a 3 vecchio però, non l'ultimo uscito. Eh sì, non erano ancora, però sono usciti praticamente insieme. E poi sopra dei diffusion model. In più gli danno, e anche quella è una parte interessante, la mappatura 3D della stanza o di quello che vogliono fare in modo tale da creare anche la profondità.
>
> Insomma, i dati sono tanti, vedete poi nel video quanto meglio va dagli altri, fa anche completamente fantasia. World of Models classico, cioè voi descrivete che cosa volete vedere e lui lo fa. Ma lo fa sempre con questa tecnica qui, cioè a partire dalla descrizione si genera dei keyframe e poi li tratta come... dei keyframe usando la tecnica dei transformer e poi li tratta come il resto.
>
> Io l'ho trovato bello, beh non solo io, X, il mio feed personale almeno di X, è esploso intorno a quella cosa qua di gente che prova, vedere, perché poi anche relativamente piccolo e quindi su una macchina decente come quella di Alessio e come quella che mi voglio comprare io gira bene. Così, ho notizia un po' di apertura anche per fare un marchetta sul video generato, andate a vederlo. Ma da qui andiamo subito alle immagini? Cosa dici?

## **[08:51] Nano Banana 3: da generazione a fotoritocco**

**Alessio**

> Sì dai allora allora allora allora vediamo di condividere qualcosa. Comunque è uscito Nano Banana 3 che è una major.

**Paolo Antinori**

> Era un'apertura di quelle di quando ti interrogano a scuola e non hai studiato e non sai cosa dire e l'unica cosa che sai è il titolo e quindi dici "è chiaramente una major".

**Alessio**

> No, il problema è che non trovavo come condividere lo schermo. Allora, apro volutamente su questa che è la schermata più noiosa che si poteva mettere per l'uscita di Nano Banana 3 prima di farvi vedere le cose belle. Perché? Perché questa riassume che cosa davvero c'è in Nano Banana 3 da un punto di vista tecnico, che a guardarlo così lo dice, vabbè, ok. Confronto con NanoBanana 2 e NanoBanana Pro, supporto dei video come input, il contesto rimane a 130k. Diceva bene, canali native alpha transparency, layered composition and segmentation, grounding with Google search. E viene da chiedere se sì va bene, ma quindi che cosa è cambiato davvero? È così innovativo.
>
> Anche perché canali alfa le trasparenze già li abbiamo visti su altri modelli, non so se vi ricordate, ci sono in GPT Image, ricordo bene, sono anche in alcuni modelli open weight. Layered composition e segmentation anche qui non è una cosa così nuova e rivoluzionaria. Però poi passiamo a capire meglio che cosa c'è in questo nuovo modello.
>
> E la sensazione che mi sono fatto io, ho che ho fatto proprio una prova rapida stamattina, è che stiamo passando da avere un modello di generazione di immagini a un tool proprio creativo per chi lavora con le immagini. Cioè, siamo ben oltre la generazione di immagini. Siamo a proprio editing, video, ritocco, eccetera, gestito completamente attraverso il modello di generazione delle immagini. Siamo molto più vicini a quello che è un software di foto ritocco delle immagini, mi viene da dire Photoshop, che ha un modello di generazione immagini. Nel sito di presentazione di Google, vedete tutte queste cose, è abbastanza impressionante.
>
> Dentro a Google Flow hanno attivato queste nuove modalità di foto ritocco, di modifica delle immagini. Ci sono alcune cose tecniche, un attimo carino, nuove, tipo questo fatto delle immagini SVG editabili completamente. Può generare delle SVG che sono multilayer, si può fare modifiche sugli SVG.
>
> L'altro aspetto su cui spingono questi di Google nell'annunciare il nuovo modello è la capacità di fare editing ricorrente mantenendo meglio di quanto succedesse prima la coerenza rispetto alle immagini precedenti. Proprio perché nel momento in cui andiamo ad utilizzare questo modello per fare foto ritocco piuttosto che migliorie di immagini, è molto probabile che andremo ad editare una stessa immagine più volte e il problema classico che si ha in queste situazioni è quello che l'immagine va a divergere rispetto all'immagine originale, quindi noi magari abbiamo modificato degli elementi dell'immagine ma tutto il resto dell'immagine, magari il soggetto non è più coerente con quello da cui siamo partiti.

## **[14:10] Ideogram 4.6 e il test 80 modifiche**

**Alessio**

> E questo mi porta a parlare di un altro modello che è uscito in questi giorni che è Ideogram 4.6 che invece è un modello open weight che fa di questo aspetto del mantenimento della coerenza nell'editing ricorrente il suo punto di forza. Qui c'è un esempio che... fa anche questi layer, chiaramente è un modello open weight eseguibile in locale con anche pochi gigabyte di memoria, quindi la qualità delle immagini e la velocità non sono esattamente la stessa cosa. Se ricordo bene, tra l'altro la licenza non è una Apache 2.0 classica, è un po' come quella di altri modelli che abbiamo visto in passato, libera fino a una certa soglia di fatturato dopo di che non bisognerebbe pagare. Però tornando al discorso dell'editing, qui c'è un esempio e fanno vedere come vengono modificate le... la stessa immagine in più turni diciamo mantenendo la coerenza. Che così può sembrare una cosa da poco però ho trovato un esempio di qualcuno su Wix che ha messo a confronto vari modelli considerati tra i più forti al momento in generazione soprattutto edit in delle immagini e ha fatto un test ad esempio a modificare l'immagine 80 volte e vedere quanto questa diverge rispetto all'immagine originale. Chiaramente è un esempio estremo perché 80 volte la stessa immagine è abbastanza improbabile però per darvi un'idea, qui sotto abbiamo quell'GPT Image 2.1 che ha 60 modifiche uno dopo l'altro ormai ha perso ogni riferimento all'immagine originale, Minimax H3 ben prima.

**Stefano**

> Nano Banana 3 fa bene, non benissimo ma comunque decisamente meglio di altri.

**Paolo Antinori**

> Interessante, questo approccio non ci avevo mai pensato. Potrebbe essere anche applicabile ad altri contesti al di là della modifica delle immagini. In questo caso è ovviamente particolarmente evidente l'impatto che ha. Appunto, per chi non sta guardando lo schermo ci sono sei immagini di un soggetto in cui gli applicano, gli mettono gli occhiali, i capelli, vanno avanti indietro. In una di esse diventa uno zombie, nell'ultimissima è del rumore bianco abbastanza in fretta e alcune invece sono costanti più o meno.

**Alessio**

> Sì, esatto, c'è in GPT Image 2.5 e in minima parte in Nano Banana 3 variazioni cromatiche, mettiamola così, i colori sono un attimo alterati, si vedono degli strani pattern sul viso della persona, però rimane quantomeno un'immagine simile a quella di partenza. Nel caso di Seedream 5.5 di Ideogram 4.6 dev, la persona ritratta nell'immagine rimane esattamente la stessa.
>
> Questo da un punto di vista tecnico è interessante perché vuol dire che il modello è estremamente stabile, è capace di mantenere l'integrità pixel per pixel della parte delle immagini non modificate e quindi, insomma, ben si presta all'editing.

**Paolo Antinori**

> Quindi, scusami Alessio, con queste tecnologie noi potremo essere in grado di modificare la copertina di LinkedIn che ha fatto Stefano e far sì che quelle persone assomiglino a noi.

**Alessio**

> In quel caso dovresti dargli il riferimento all'immagine giusta delle persone. Quello che sicuramente puoi fare è modificare le tre persone che ci sono lì, diciamo cambiare qualcosa delle tre persone che ci sono lì mantenendole fedeli a quelle che sono, cioè altre tre persone.

**Stefano**

> Ma tanto peggiorerà. In questi sette giorni ci sarà una specie di calendario dell'avvento quello per la nostra live, le immagini peggioreranno sappiatelo. Questo era quanto di meglio volevo fare, poi vedrete le prossime teaser.

**Alessio**

> Comunque finendo su Ideogram 4.6 dev quindi open weight relativamente grosso in realtà come modello perché mi sembra che sia oltre i 10 billion di parametri. Molto meglio in editing che in generazione delle immagini. Generazione delle immagini ho fatto qualche prova, ho visto anche delle recensioni, soffre un po' di alcuni problemi classici dei modelli di generazione con l'anatomia delle persone piuttosto che... altri problemi diciamo ricorrenti ma in editing è estremamente forte proprio per questa cosa che vi dicevo del... della capacità di mantenere la coerenza pixel delle parti non modificate delle immagini.

## **[20:14] Da Ghibli agli abbonamenti LLM**

**Stefano**

> Quindi questa cosa qua, ma fammi capire una cosa, oltre alla modifica fotorealistica o simil fotorealistica come mi hai fatto vedere, la usano anche per fare modifiche come quelle che abbiamo visto in passato, tipo Studio Ghibli, cose così, o è un'altra parrocchia quella lì?

**Alessio**

> Sì sì assolutamente, no no no assolutamente assolutamente, anche quello sono tutti i use case supportati sia ovviamente da Nano Banana 3 che ne fa ormai già dalle versioni precedenti un punto di forza che anche da questi a questo Ideogram 4.6. Ci sono vari esempi, in realtà, mostrati sul sito. Anche da un punto di vista della... Non so se vi ricordate, abbiamo parlato spesso della capacità di generare testo, di fare cose tipo fumetti, eccetera. Vanno molto bene, assolutamente, tutti e due.
>
> Quello su cui un modello come Nano Banana ovviamente sbaraglia la concorrenza open tipo questo Qwen Image Ideogram 4.6 è la conoscenza del mondo, chiamala così. Ci sono alcuni test in cui si dice per dire di generare immagini di persone famose piuttosto che personaggi noti dei fumetti o di... supereroi eccetera, su queste cose un Nano Banana chiaramente fa meglio perché è più che un modello di generazione immagini è tutta...

**Stefano**

> Certo, chiaro, chiaro. Non è agganciato il mondo delle immagini. Tra l'altro, un'altra curiosità. Invece video, l'ultima cosa significativa che abbiamo visto è Minimax H3? C'è un po' di silenzio, li sbaglio.

**Alessio**

> Sì, onestamente non mi sembra di ricordare cose particolari dopo quello, specialmente nell'ambito open, con tutto che Minimax H3 è stato un rilascio pesantissimo e c'è tutt'ora tanto lavoro, tanta evoluzione a partire da quello in ottimizzazioni... sia dal punto di vista della qualità che dal punto di vista dell'efficienza, specializzazioni, eccetera.

**Stefano**

> Sì, devo dire che Google, almeno a livello storico, ci ha abituato che dopo una major di Nano Banana arriva la major anche dei video, perché in qualche modo sono legati. Adesso sono molto concentrati anche loro sui world model, per tornare al primo argomento con Genie, eccetera. Poi, va beh, stanno facendo un sacco di cose belle, Google.
>
> Magari, restiamo un attimo su questo, anche se ci sono poi altre notizie in altri mondi che sono interessanti. Anche lì, il mio feed continua a insistere, io l'ho provato molto poco devo dire, quindi faccio fatica ad avere un'opinione forte, continua a insistere che Nyon sia oggi il miglior modello per fare coding e cose complesse soprattutto nel coding in circolazione. Meglio di Opus, meglio di Sol. Non cito volutamente Fable e Astra in questa cosa perché in realtà a livello di coding, cioè di execution sul coding, stessi vendor consigliano il modello leggermente più piccolo, sia per un discorso di costi che per un discorso di non farsi troppe peppe. I due grandi fanno meglio su altre cose, scienza, brainstorming, dare risposte di grande complessità, eccetera eccetera. Devo dire che io un po' tentato da Neon, almeno provarlo con un abbonamentino piccolo lo sono, e peraltro devo anche ragionare degli abbonamenti del prossimo anno, sto facendo fare in questo momento e ci metterà del tempo per tutte le richieste che ho fatto ad Hermes, un'analisi di tutte... di tutti gli abbonamenti che ci sono in giro, almeno 3 o 4 più importanti cinesi, 3 o 4 più importanti occidentali, vediamo cosa mi dice, poi magari questo l'ha posto, che cosa mi ha detto.

**Alessio**

> Poi il problema è che l'analisi di oggi tra due settimane non è detto che valga più.

**Stefano**

> E no, capito, sì, allora, questo è vero, l'ho sempre pensato così anch'io, devo dire che sono un cliente annuale soddisfatto di GLM, nel senso che quando l'ho fatto, quando l'ho fatto avevo il timore che dici tu, boh, lo fai adesso poi che cacchio esce... Gli aggiornamenti sono arrivati e quindi... Sì, cioè c'è di meglio per carità nei Frontier Model, ma c'era anche quando ho fatto l'abbonamento. Però il rapporto qualità-prezzo è notevole. Cioè comunque siamo ad un livello Opus, magari non 5.5 come immediatamente prima, che tra l'altro ci aggancia ad un'altra news interessante che... magari menzioniamo, Raschka che è un famoso ricercatore, divulgatore sul mondo degli LLM. Lui ha una bellissima newsletter se la volete seguire ma soprattutto ha scritto due bellissimi libri, il primo dei quali io l'ho consumato qualche tempo fa e ho ordinato il prossimo per le vacanze di Natale.
>
> Che sono come... Allora, il primo è anche tradotto in italiano, esiste la versione tradotta da Apogeo che dice che è tipo come trainare un LLM da zero e vi prende per mano e vi fa capire come fate un transformer scrivendo il training vero proprio di un transformer piccolo, sufficientemente piccolo da poterlo fare sul Colab ed è molto interessante. Il secondo invece è sul reinforcement learning, esattamente lo stesso modo. Lui è un bravissimo ricercatore e divulgatore come dicevo è stato anche da... non da Darkash ma dall'altro, fare l'intervista lunghissime, non mi viene il nome...

**Paolo Antinori**

> Flex Freedman?

**Stefano**

> Bravissimo, Lex Friedman. Io l'avevo conosciuto lì un anno fa. La sua newsletter va la pena leggerla, spiega molto bene tutto quello che esce, come sono fatte le architetture, cioè va la pena leggerla senza i tematici come me ovviamente, però va la pena leggerla per quello e lui ha fatto... vediamo se riesco a condividerla questa cosa, si trova il link... ne abbiamo tanti di link questa settimana, faccio fatica. Comunque lui ha fatto questo post in cui paragone, intanto lo racconto poi lo condivido appena lo trovo, lui racconta come i frontier model siano più o meno avanti di 6 mesi ancora rispetto agli open weight.

## **[26:45] Raschka, Qwen 4 e Minimax M4 Max**

**Stefano**

> E in questo, secondo me, adesso proprio non riesco a trovarlo, link, vabbè ma comunque il succo è quello lì. Gli open weight sono indietro di circa sei mesi ma io sottolineo una cosa che è la stessa che dice lui: non confondete open weight con local inference. È vero che l'open weight potete farlo girare anche in local ma se guardate dove stanno al top, Claude Fable 5.2, Gemini Carbon e sotto il pre... sia un Openweight ma che è Kimi K3.1 Pro che non è piccolino, cioè il locale non lo fate girare mai. Il primo forse che gira in locale di questo grafico è un Gemma 31 Billion. Poi in realtà lui tratta anche tutti gli altri però...
>
> Questo è il libro che dicevo, Build a Reasoning Model from Scratch.
>
> È interessante vedere come lui faccia questo paragone andando a prendere la baseline la fa su Fable 5.2 e poi va indietro Fable 5.1, Fable 5 e gli altri e dove trova lo stesso score più o meno posiziona il modello open weight che sta a quello score lì. Quindi praticamente ci sta dicendo che il K3.1 Pro equivale a Fable 5.1, Amazon Ergo equivale a Fable 5. 177 giorni, cioè sei mesi di ritardo per quanto riguarda Amazon Ergo. Però, nel senso ci ricordiamo tutti che eravamo a lanciare i corriandoli alle stelle filanti quando è uscito Fable 5 e tutti urlavano le GI che poi non è, poi qui, poi lì. Però oggi abbiamo un modello open weight che fa esattamente quella roba lì per cui lanciavamo i corriandoli alle stelle filanti.

**Alessio**

> Sì, e in più aggiungo che è vero che un conto è avere l'open weight, un conto è l'open weight che gira sul computer di casa, però nel momento in cui il computer di casa non è proprio così schifoso, i sei mesi, sei porti a dodici, diciotto mesi ci arrivi.

**Stefano**

> Sì, anche secondo me adesso la prima cosa che gira sul computer di casa lui la mette a livello di... lo vedo DeepSeek forse che lo mette a livello più o meno di un Opus 5.

**Alessio**

> Io più o meno teorizzavo questa cosa l'anno scorso a AI Conf. Vediamo per quanto dura. Per come la vedo io, pensa all'uscita di Qwen 4 35 billion che non sarà il miglior modello del mondo, però ci permette di fare quello che fino all'altro giorno facevamo con un modello grande tre volte tanto che a sua volta era al pari con un modello frontier di un anno fa e adesso gira su un computer con 16 giga di memoria video.

**Stefano**

> Sì, sì. Poi ribadisco quello che invece poi vediamo sui modelli open weight, non necessariamente locali, è quella roba qui. Condivido un'altra cosa che una cosa che condividiamo spesso, discussa finché vuoi ma ci dà un polso, che è questa no? Cioè se noi guardiamo qui così ci agganciamo la prossima notizia Minimax M4 Max, questa ha vicino questo 3.1 Pro che nominavamo prima, quindi anche Minimax è lì così come M4 Max, ci stiamo molto avvicinando, non ai Frontier perché i Frontier corrono ma ad un livello di intelligenza nell'open weight che è più che sufficiente per fare gran parte dei lavori knowledge working specialmente legati al codice. Non so, me la vedete voi, ma siamo lì.

**Alessio**

> Assolutamente.

## **[34:30] Anthropic, Amodei e rischi R&D**

**Stefano**

> E... e che i modelli corrono, i frontier corrono, l'abbiamo detto un po' l'altra volta col fatto che ci sono modelli che a noi non sono ancora stati rilasciati ma che sicuro internamente vedono cose... pazzesche e declatanti. È uscito tra l'altro un altro articolo di Anthropic del gruppo di ricerca stavati ieri sera, nostra sera, sugli rischi dell'allineamento, i rischi del R&D, research and development, gestito completamente dai modelli. Allora,
>
> Purtroppo stanno facendo così tanto rumore su questa cosa che... e il fatto che si è tanto in concomitanza con l'essersi affacciati in borsa fa un po' pensar male, sono sincero. Cioè, sembra un po' il voler far rumore per forza, politica del terrore a cui gli americani sono abbastanza affezionati.
>
> E boh, c'è questa cosa qua. D'altra parte c'è che a loro vanno dietro tutti gli altri e rimane il fatto che si continui a parlare di rischi e quando guardi gli swarm lavorare, sto un po' occupando di quella cosa lì, adesso è, almeno anche leggendo gli articoli, indipendenti, di ricerca. Non su cose successe ma su ricerche fatte su piccola scala ma se provi a pensare su grande scala qualche rischio in quel senso lì.

**Paolo Antinori**

> Sai che stavo riflettendo su questi argomenti proprio stamattina perché stavo ispirato dal fatto che è stato annunciato che Amodei è stato eletto uomo dell'anno del Time Magazine giusto ieri. C'era, ho cercato, cioè volevo vedere se c'era qualcosa di contestuale e il Time ha messo fuori un collage di interviste sue, un'oretta, un specie di documentario in cui prendono pezzi vari, uno di Dark Ash e di altri, e si sente un po' lui che parla.
>
> Bello, devo vederla. E come ti accennavo prima della puntata, ho apprezzato il fatto che almeno in qualche intervista gli intervistatori hanno fatto il loro vero mestiere e hanno fatto delle domande difficili, e se la risposta che dava lei era troppo politically correct, cercavano di incalzare e di fargli presente le idiosincresie, quindi è anche interessante da quel lato. Comunque tutto questo per dire che a un certo punto parlavano del solito argomento del rischio della sicurezza e tutto quanto, che come dicevi tu può essere legato a intenzioni eticamente discutibili su fare un po' di pressione, fare tirare l'acqua al proprio molino e tutto quanto.
>
> Ma mi ha portato a riflettere sugli eventi di quest'anno ovvero quando per prima Anthropic aveva parlato o annunciato Mythos modello super potente padre di Fable troppo potente per darcela a noi che mi aveva fatto un po' cascare le palle perché ti dice ah, c'ho una roba bellissima ma non te la posso dare e mi sembrava appunto una scena di questo tipo. E vabbè, e alza il cazzo, insomma, la risposta. In realtà poi, col senno di poi, e negli ultimi, quantomeno gli ultimi tre mesi per me al lavoro, dove si è passato un sacco di tempo a smettere di fare il mio lavoro principale e cercare di fare, di tappare buchi come una nave che affonda su sicurezza presunta del futuro, tra due settimane di quello che è, ripensando a ritroso...
>
> Forse non è stata una cattivissima idea quella di dire abbiamo scoperto che abbiamo un tool che può fare dei pasticci nell'ambito della sicurezza, forse meglio che non lo rilasciamo perché sembra che anche senza quello i malintenzionati ci siano arrivati a fare tutti quei pasticci, figurati se gli davamo il tool! Sì, è stata proprio questa la mia considerazione, quindi ho detto cavolo, mi piacevano le mie posizioni un po' critiche, ma forse avevano ragione.

**Alessio**

> Figuriamoci!

**Stefano**

> No, è il solito punto che dico, loro hanno una visibilità che nessuno di noi può avere, per quanto stiamo attenti a tutto, ci interessiamo tutto e comunque lavoriamo per un'azienda che pur con un business diverso è una delle big tech. Ci dà una visibilità indubbiamente, non certo quella che ha Amodei, però quella che hanno i ricercatori di OpenAI o di Anthropic. E se continuano a insistere su questa cosa, qualcosa di vero c'è. Così come continuavano a insistere, guardate che il 90% del codice che entro la fine del 2026 sarà scritto dall'AI,
>
> C'erano dei programmatori biondissimi che dicevano no, fatemi vedere le pull request e questa, ma rimane il fatto che è così alla fine del 2026, cioè non so voi che sensazioni abbiate se non è il 90, è il 75? Ma secondo me sto basso.

## **[39:45] 90% codice AI: da tool ad adozione**

**Paolo Antinori**

> Non so, mi sto concentrando sempre di più a chiudere il ciclo di verifica automatica, andando i pezzi e gli strumenti e le news di, peraltro, settimana scorsa, ma anche questa settimana, sono che persone più intelligenti di me stanno applicando questi concetti, stanno portando il concetto di Lean, di cui si parlava settimana scorsa, di validazione matematica ai linguaggi e...
>
> E già l'abbiamo annunciato la settimana scorsa che lo stanno facendo, questa settimana ulteriormente Google ha rilasciato un modulo per fare la stessa cosa su Rust, dove dicevano, un conto Rust ti dà le garanzie di accesso alla memoria, ma non ti dà le garanzie logiche dappertutto, che quello che stai facendo abbia senso. Ci sono ancora alcuni dei casi in cui conversioni di tipo o cose del genere possono fallire.
>
> E allora stanno applicando quel concetto di verifica formale a build time così che tu la puoi vedere quindi non mi ricordo più perché stiamo parlando di questa cosa ma è un come si dice...

**Stefano**

> No, parlavamo di Amodei.

**Paolo Antinori**

> Cioè nel senso che è tutto quanto collegato se vuoi vedere, loro vedono cose, non ci possiamo permettere di avere dei buchi. Tu stavi chiedendo: ci possiamo permettere di avere qualcuno che legga il codice? No, e anche le persone sveglie si sono accorti che forse devono farlo ancora di meno o quantomeno farsi aiutare ulteriormente da tool per prevalidare quanto più possibile.

**Alessio**

> E sì, è un po' questa cosa, no? Che poi voglia convincere le persone. Giusto questa settimana io mi trovavo a discutere con un paio di persone che lavorano con me e che si lamentavano della fatica di nuovo nel guardare e correggere codice e documentazione generata e io dicevo sì va bene ma... cioè... il gioco si è spostato, usiamo i tool per fare la review, per fare... riassunti di quanto è stato generato eccetera. E la risposta che ho ottenuto è però non voglio diventare 100% dipendente dai nuovi tool.

**Stefano**

> E però anche lì, la risposta è la stessa che 15 anni fa, più o meno, Davo ha sempre un collega che Alessio ricorderà a Paolo. Si parlavano, forse non erano ancora nemmeno nella nostra stessa azienda, a cui dicevo sì va bene ho capito che ti piace il Mac ma forse è il momento di usare un IDE.
>
> E mi dava le stesse risposte, ma non voglio essere completamente dipendente da questa cosa, voglio poter greppare i miei file e grepparli, però è ora di fare un passo avanti. I tool sono tool, vanno usati come tali e ogni epoca hai i suoi tool, perché altrimenti se andiamo indietro di 35 anni io sono certo che c'è stato qualcuno che ha detto ma io non voglio smettere di bucare le mie schede perforate perché scrivere sulla tastiera scomodo. Sono sicuro che qualcuno l'ha detto nella storia. Resta questo. Un tool è un tool. Questo è particolarmente intelligente, fa particolarmente impressione, ma resta un tool. Sei tu a scegliere se, come, quando usarlo.

**Alessio**

> Soprattutto come, perché non è che il tool è magico e risolve tutto.

**Stefano**

> Vero, ma d'altra parte non puoi rinnegare che esista un tool, perché sennò andiamo ancora col calesse. Tra l'altro su questa cosa qui, dopo dramatizzo un secondo perché ho una cosa da vedere bellissima, non ve l'ho detta prima così la vedete a punto.
>
> Però ho avuto una conversazione con amici che sono venuti a pranzo nei giorni scorsi di festa che fanno tutt'altro nella vita, insegnante e commerciante online diciamo, che hanno scoperto hanno cominciato ad usare seriamente l'AI in maniera genetica perché sono tutt'altro che sprovveduti loro, hanno sempre usato l'AI ma più come chat. Invece, senza che io glielo dicessi, hanno iniziato a fare il salto verso gli faccio fare cose, gli faccio mettere a posto il mio negozio online, faccio la valutazione dei prezzi su eBay, delle pipeline, pur non usando ancora Hermes o cose più evolute, ma sempre attraverso gli strumenti che fornisce oggi OpenAI.
>
> E hanno detto che questo cambia completamente il modo di... Eh sì, benvenuti. Nel senso che, però, benvenuti voi che non fate il mio lavoro, che non fate il lavoro dello sviluppatore. Per me è stata interessante questa conversazione perché le persone smart, perché io le loro le ritengo molto smart, che fanno lavori completamente diversi, stanno cominciando ad apprezzare che l'AI non è più solo, come ha detto lui dalla coppia, un'alternativa Google per fargli le domande, ma è molto di più. Questo è un aspetto di sicuro interessante e che si lega un po' a queste cose della diversa visibilità in un certo senso. C'è la visibilità massima che abbiamo detto dentro i laboratori, aiuto aiuto. C'è la nostra di entusiasti che l'hanno usata a tempo e c'è quella del grande pubblico che sta arrivando. Quindi il grande pubblico che arriva, la diffusione come quella che stata dei telefonini, forse io ci scommetto abbastanza su questo.
>
> E però è il bisogno di tempo, il bisogno di tempo per la società di adattarsi, che è l'altro discorso che fa Amodei, tanto per stare su Amodei spesso. Rallentare, e lo dice bene Dark Ash, lo dicevo la volta scorsa, rallentare, ma più rallentare, più ancora che per aiuto ci uccidono tutti, che è ovviamente l'estremo da Doomer, rallentare per dare tempo alla società di adattarsi ad una rivoluzione industriale che sta correndo ad una velocità tale che altrimenti è difficile. Cioè anche solo legiferare, oggi è impossibile, come fai a legiferare, cioè l'Europa ci prova ma...

**Paolo Antinori**

> Cursor applicato al corpus delle leggi.

**Stefano**

> Cusiline applicato al corpus delle leggi. Ci arriviamo, prima sdrammatizziamo un attimo.

## **[47:30] Hermes quotidiano: regali e palestra**

**Paolo Antinori**

> Vuoi sdrammatizzare? Io ho chiesto al mio Hermes di mantenere un segreto e lui mi ha detto che manterrà un segreto. Non sono sicuro se lo farà ma lui me l'ha promesso. Non sto parlando di niente di troppo compromettente ma fondamentalmente mi sono fatto aiutare da Hermes per fare una ricerca su che cosa regalare a mia moglie perché è un qualcosa di cui io non ho molta familiarità e allora gli ho detto senti ma che cos'è la versione migliore per questo discorso, piuttosto che il pacchetto completo che se uno lo apre il giorno di Natale con tutti i negozi chiusi riesce a giocarci senza che gli mancano dei pezzi e mi ha aiutato... no no,

**Stefano**

> Tento non tradirti tu, che tua moglie ci ascolta.

**Paolo Antinori**

> Se dice sempre così... e quindi niente, alla fine mi ha aiutato, è stato interessante, abbiamo... ho fatto l'acquisto e mi sono reso conto che forse poi non so se capita anche a voi ogni tanto io faccio delle richieste all'AI per farmi aiutare o per dare risposte a post o a commenti anche sul software su varie cose e talvolta mi dimentico di dirgli che poi ho mandato la risposta che dovevo e lui mi sta sempre addosso mi dice ah guarda che poi ti devi ricordare di rispondere a questo ed è fastidiosissimo questa cosa qua colpa mia che non glielo dico ma funziona così. Allora questa volta siccome ho imparato gli faccio guarda glielo dico così smette di dire non premere scatole e glielo ho detto
>
> E soltanto che la mia istanza di Hermes si è condivisa con la famiglia e quindi gli ho dovuto dire senti io ti dico un segreto ma tu non dirlo a nessuno perché se nella conversazione con mia moglie salta fuori che tu gli racconti cosa ho preso per regalo di Natale mi rovini tutta la sorpresa e lui ha capito per cercare di convincerlo a essere mio complice gli detto guarda non puoi diglielo fino al 25 dicembre poi lì se vuoi diglielo diglielo perché a questo punto sarà svelato
>
> e lui mi ha detto sì, guarda non ti preoccupare, lo farò, lo metto nella mia vault di memoria indipendente non condiviso con gli altri agenti e quindi in teoria dovrebbe rimanere ora sarebbe divertente andare a vedere se riusciamo a farlo spifferare non lo so, non mi aspetto che salti fuori questa cosa però...

**Stefano**

> Allora intanto sicuramente adesso Chiara che ha sentito questa cosa, tenterà di fare social engineering ad Hermes per sapere il regalo di Natale e sarebbe bello saper se ci riesce. Ma l'altra cosa che voglio sapere è se la sveglierà con un messaggio a mezzanotte e un minuto come un bambino di 6 anni che vede che il 25 glielo può dire ed è entusiasta di poterglielo dire.

**Paolo Antinori**

> Non gli abbiamo ancora dato tutta questa agenticità alla casa, però potenzialmente potrebbe. Tanto la lampadina la sa controllare, Alexa la sa far parlare, quindi potrebbe facilmente.

**Stefano**

> No beh, ma come è messaggio telegramma?

**Paolo Antinori**

> Può anche persino far partire la rumba e venire in stanza e dar fastidio se vuole.

**Stefano**

> Bello questo, interessante. Su questo tema dell'uso diverso di agenti, io che come i miei colleghi sanno da sempre ci tengo a tenermi in forma ma che ultimamente non ero stato così bravo, mi sto facendo aiutare da Hermes che è un rompipalle gigantesco ma bravissimo a tracciare i pasti, farmi fare gli allenamenti, queste cose qua. Tanto che potrebbe diventare un prodotto.

**Alessio**

> Stai dicendo che anche i personal trainer e i nutrizionisti devono guardare

**Stefano**

> Sono andati. Per me sono andati come professionalità. Nel senso che no, sicuramente loro sono più bravi, però io che da tanti anni sto attento a quegli aspetti lì, so che cosa chiedere, so come è. E lui mi fa il meal plan, mi traccia i pasti, mi prepara le schede di allenamento, si lamenta se non ho degli attrezzi, dice però questo vai a comprarlo, se no che cacchio facciamo qua. Mi sgrida quando non faccio mobilità, quello tantissimo perché a me non piace, sono onesto, una risponde e mi dice però così...

**Paolo Antinori**

> Mi stai dando un'idea per un nuovo gadget che credo che non ci sia ancora fuori nella smart fit e queste cose qua un apple watch che ti dà la scossa o qualcosa del genere.

**Stefano**

> Eh sì, quello sarebbe bello, quello sarebbe bello. No, però è interessante perché io gli sto dando, la sto prendendo da tutti due i punti di vista. A, voglio rimettermi in forma come dico io. B, mi interessa come lui tratta questo volume di dati che comunque gli sto fornendo ampio, cioè tutti i pasti, tutte le pesate, la pressione, tutti i dati dall'orologio perché tra l'altro... da bravo Hermes, bravo GLM, gli ho detto io ho questo orologio, cosa faccio? Ti do gli screenshot dell'applicazione. Lui mi fa no, ma aspetta fammi vedere. No, ma guarda l'applicazione nel web ha un mezzo buco, se tu mi fai quel quello qua, te li scarico io. Ok, fai.
>
> Quindi tratta un discreto volume di dati e devo dire che lo fa molto bene. Mi è piaciuto. Avevo sentito un video di San Filippo che lo fa con ChatGPT, perché con... se faccio il condivido, anche con questa mania per la forma. E però con ChatGPT è interessante, ma volevo provarlo più agentico. L'ho fatto e sono molto molto soddisfatto sia di quello che fa che dei risultati.
>
> Ma adesso sdrammatizziamo per davvero. La cosa che non conoscete neanche voi, torniamo da Amodei perché questo secondo me è slop, slop advisor, ma è uno slop capolavoro. Me quello che era fatto merita l'Oscar. L'Oscar per questo... no. È di una bellezza con la musica anche.
>
> No, ditemi se i due ladri di mamma ho perso la R e ho fatti con iloney a modè non sono un capolavoro vero.

**Paolo Antinori**

> È geniale devo dire la verità, è geniale.

**Stefano**

> Poi va avanti, ci sono anche tutti gli altri personaggi che entrano, delle Yai, compreso Jensen che consegna la pizza, eccetera eccetera. Guardatelo, vi vedo i link in descrizione, è bellissimo, sono tre minuti super divertenti, ma volevo quell'immagine lì perché abbiamo parlato di Amodei, sono veramente stupidi. Però l'in, dicevi tu, l'in applicato alle leggi. Torniamo seri.

## **[54:40] Lean sul corpus legale e su Alexa**

**Paolo Antinori**

> Sì, in realtà qui stiamo andando, cioè stiamo allontanando dall'AI, quindi non è di persona news AI, una news di tecnologia, ma è interessante e affascinante perché viene dall'ambito informatico, matematico e di queste tecnologie che delegando all'AI riusciamo a padroneggiare meglio.
>
> L'IN, per ricordare a tutti, è un linguaggio formale nato nel mondo matematico per validare le dimostrazioni matematiche. Quindi, tutta quella roba che quando noi andavamo alle superiori, o quando Alessio, che si vanta sempre che faceva le Olimpiadi di matematica, imparava e quelle cose le...

**Alessio**

> Non è vero che mi vanto.

**Paolo Antinori**

> Avete presente quando vi fanno la dimostrazione dell'intorno di un punto? Io mi ricordo questa come la prima cosa oscura che mi hanno insegnato alle superiori e detto di cosa stiamo parlando? Cosa è piccolo a piacere? Cosa state dicendo? Quelle cose che mi lasciarono un po' perplesso, qualcuno che ci... Chi crede nella matematica, insomma, dimostra che... del fondamento e quindi abbiamo costruito tutte le logiche che abbiamo su questi principi base. Soltanto che alcune volte rimangono un po' astratti e alcune volte ci si perde qualche pezzo, tant'è che tutte le volte, anche prima dell'AI per cui qualcuno dimostrava qualche teorema, qualche cosa, viene in mente l'ultimo teorema di Fermat, ci volevano poi dei mesi di peer review, di validazione, di gente che capisce bene il problema. Legge letteralmente il codice di quello che stato fatto e controlla se non ci sono degli errori, fa debug manuale di questa cosa e serviva un chile di dottorato per fare questo mestiere qua. La comunità ha detto che forse i computer ci possono aiutare in questo, non magicamente ma in maniera ispirata alla computer science e all'informatica, possiamo scrivere un software a cui diamo le regole, lui segue le regole e verifica che la risposta sia corretta o non sia corretta. Pensate al Prologue, pensate a queste cose qua, perché le ha studiate un pochettino. Non è la stessa cosa, ma l'idea è quella, insomma, avere delle garanzie. Quindi c'è questo linguaggio per avere garanzie e si chiama Lean ed è applicato nell'ambito matematico, ne abbiamo sentito parlare queste settimane con la dimostrazione di... qual era l'ultima? Di Riemann.
>
> Però quella tecnologia è di per sé trasferibile ad altri contesti e qualcuno ha detto ha una buona idea. Magari potremmo applicarla al corpus legale americano, quindi tutte le leggi che abbiamo, innanzitutto per verificare se c'è della coerenza tra di esse, non ci sono delle contraddizioni, ma soprattutto per essere usato come gate, tutte le volte che ne andiamo ad aggiungere una. Visto che le leggi sono un corpus in continua evoluzione, capita di aggiungere qualcosa. Sa mai che aggiungendo questa nuova legge andiamo a contraddire qualcos'altro, o lasciamo un buco aperto di qua o qualcosa del genere? Come facciamo ad avere una garanzia di questo tipo? O vai dalla Corte Suprema ai gente che legge tutto quanto il libro e ti dice se si trova delle incongruenze, oppure usi un software per farlo. E recentemente hanno fatto questa cosa per il corpus delle leggi americano, che è interessante.
>
> Onestamente, essendo le leggi e aspetti umani, non sono sicuro se possa davvero essere conclusivo o funzionare, ma ho apprezzato tantissimo l'iniziativa. Il fatto di dire, hey, Clodo, Hermes, che ne dice se applichiamo l'in alla dieta di Stefano, nutrizionista, e scopriamo quando mangia delle cose che sono una contraddizione in termini? L'applichi e lui ti sa dare questa risposta.

**Alessio**

> E se ve lo state chiedendo l'hanno fatto anche per quella italiana.

**Paolo Antinori**

> Ecco, non lo sapevo quello.

**Stefano**

> E se ve lo state chiedendo non l'ha fatto una persona qualunque ma è il nuovo progetto di un nostro ospite Domenico Gagliardi, sentite l'intervista che ho fatto inizio anno. Forse Nostro ospite credo anche al nostro ascoltatore se magari vuole venire a raccontare, magari salti dentro il live Domenico se vuoi giovedì 17 ore 21 prima live.

**Paolo Antinori**

> Poi che peraltro ho un caso d'uso adesso che sto parlando con voi ad alta voce, mi sono reso conto che anche io ho un caso d'uso. Ve lo racconto per curiosità. Mi sono scritto un'integrazione, una skill per Alexa per collegarsi a mio media center che si chiama Jellyfin e non c'era e quindi adesso posso dire, e Alexa fai partire questa canzone della mia libreria, funziona. Gestire la lingua in Alexa è un super casino anche quando lo fa l'AI, perché tendenzialmente se tu aggiungi o modifichi una frase rischi di andare a rubare quella frase ad un altro intent non ti accorgi ma lo confondi e non c'è un vero framework fisso per verificare queste cose puoi fare molto integration test e comunque ogni tanto qualcosa ti perdi e soltanto nelle ultime interazioni sono arrivato ad avere una maturità tale per cui mi accorgevo di questi errori. Adesso proverò a chiedergli di applicare l'IN, sono curioso di vedere se funzionerà meglio.

**Stefano**

> E tra l'altro è simile a quello che raccontavamo di Truss la settimana scorsa, il linguaggio pensato per gente, questa cosa applicato al software. E anche una cosa che è uscita di Google, questa settimana su Rust, la nominavi prima tu, giusto?

**Paolo Antinori**

> Sì, sì, c'è il link da qualche parte, non mi ricordo, è ufficialmente sotto il dominio di Google, ed è appunto, come cerchiamo di spiegare, un ulteriore strato di validazione sui software scritti in Rust che ti dà alcune garanzie meccaniche quando compili, ma che non ti dà garanzie su altri aspetti di errori logico-semantici, se vuoi. Che questo modello, scusatemi questo software, questa validazione può applicare e quindi lo rende ancora più solido.

**Stefano**

> Sì, si chiama Google Anil, c'è un repository GitHub, open, se volete andare a vedervelo, io te lo nominava Paolo per noi, ma io non l'ho ancora studiato, però è una delle cose nella mia to-do list, di sicuro, perché è interessante proprio quello che dici.

## **[1:02:30] Agenti Google e Hermes 1.0**

**Stefano**

> Stando nel mondo Google, per andare poi verso la chiusura, ma parlando di questi dieci minuti di un altro trend forte di questo periodo, anche Google è uscita con i suoi agenti. Si chiamano... adesso ve lo trovo... Chiamano agent, vabbè uno è agent qualche cosa e l'altro, aspettate che li trovo, Gemini agent, esatto, e Minions tipo Iminions. Tra l'altro questa è un altro trend se vogliamo di cercare di renderli in qualche modo delle entità con cui interagire.
>
> Ha fatto meta, lo fa in parte ChatGPT con i DoZ e anche Google arriva a questo. Ovviamente il vantaggio, se vogliamo, di Google è quello ben noto di poter integrare bene tutto con Workspace, quindi questi agenti lavorano in cloud ma avendo accesso, se volete, a tutto il vostro workspace, la mail, i documenti, i fogli di calcolo, eccetera eccetera. Sono molto promettenti. Io continuo a essere affezionato al locale, al controllare almeno la parte degli agenti con Hermes, ma perché abbiamo un background diverso. Capisco che queste cose qui, il successo pazzesco che fatto GrokBot sia negli Stati Uniti che ormai in Italia, è dovuto a questo, che sono veramente plug and play. Tu fai l'abbonamento e cominci ad usarli e fanno cose per te. Di GrokBot dicono tutti benissimo, io l'ho provato, devo dire che è molto bello, funziona molto bene, poi non... credo farò mai l'abbonamento a GrokBot, ma questa è una scelta. Tra l'altro intanto è uscito Hermes Sonnet Zero, vero Paolo? Io mi sono perso via su quello, non aggiornavo da un po'.

**Paolo Antinori**

> No, devo dire la verità, non ho approfondito più di tanto perché l'ho scoperto per caso, stavo fixando qualcosa nella mia flotta e mi fa, ah, ho scelto Hermes 1.0, ho detto, oh wow, 1.0 è qualcosa di grosso. Sì e no, senso che in realtà hanno deciso che a livello della natura italiana andato 1.0, non è stato un drasticissimo rottura rispetto al passato e credo che sia legato anche per loro al... al concetto di venderlo come managed platform, perché anche Hermes è consumabile in quella forma. Quindi purtroppo non sono ancora particolarmente pronto a parlarvi di Hermes 1.0, perché cosa fa? Posso dirvi che abbiamo contribuito del codice nostro dentro, se qualche feature arriva anche da noi, ma Hermes è una comunità amichevole, quindi in fixate le cose.
>
> Se gli altri 160 miliardi di bot che leggono il vostro codice non umani assolutamente sono d'accordo ve lo mergiano.

**Stefano**

> No, hai ragione sulla cosa che l'idea è quella di andare managed. Infatti, qualche settimana fa era uscito l'app per il telefono. È uscito l'app per il telefono per interagire con il vostro Hermes, in particolare quello managed, direttamente dall'app anziché usare un'interfaccia con un telegram tipicamente o con altri software di chat.

**Paolo Antinori**

> E peraltro ne uso un'open source che te avevo girato che adesso non mi ricordo più come si chiama perché ho perso il telefono.

**Stefano**

> Sì, allora loro hanno lavorato tanto anche sul concetto di computer use e quindi le nuove versioni usano meglio il computer su cui risiedono e fanno pipeline più complesse. Diciamo che un po' il trend è quello lì, è lo stesso in cui era andato OpenClaw. Non mi è chiarissimo che fine faccia OpenClaw, adesso che sono usciti i Doz, cioè resterà come immagino community open source di ricerca e sviluppo ma immagino che OpenAI punti sulla versione managed e sui dots. Questo francamente non mi sono interessato perché non lo uso da tempo. Io direi che su questo possiamo andare in chiusura se non avevamo nient'altro di particolare da dire.

## **[1:07:30] Chiusura: live e sfera di cristallo**

**Stefano**

> Andando in chiusura possiamo intanto dire che 17 abbiamo la live alle 21 che sostituisce una puntata del sabato successivo 18-19 e poi i sabati successivi sono credo la vigilia o natale e il 31 o il 1 addirittura ma adesso fatemi guardare dunque il sabato successivo sono no santo stefano e il 2
>
> Quindi per quelle due date riproponiamo il format dell'anno scorso che è piaciuto tantissimo soprattutto a noi e quindi lo rifacciamo perché ci è piaciuto farlo, che è cosa abbiamo imparato da quest'anno, cosa è successo durante l'anno nel mondo delle IAI e Sfera di Cristallo che ci spaventa tantissimo perché è difficilissima ma abbiamo azzeccato tutto l'anno scorso quindi ci riproviamo. Avevamo detto che era l'anno degli agenti, avevamo detto che era l'anno delle code review assistite e che modelli di frontiera avrebbero fatto danni di sicurezza. 3 su 3, bravi!

**Alessio**

> Tutti a correre a guardare l'episodio della divisione.

**Stefano**

> Io l'ho già fatto quindi non ho sparato a caso, ho letto il transcript al volo. No, bravi, quindi seguiteci sia per capire cosa è successo ma seguiteci anche per sapere cosa succederà perché noi siamo bravi ad apprendere ma soprattutto pronti a farci le domande il 17. Ci vediamo online il 17. Ciao ciao. Devi. Io devo decidere,

**Paolo Antinori**

> Portare qualcosa da bere il 17 devo ok

**Stefano**

> Devo dire che, questo non so se posso dirla, beh aspetta non dico la marca, però mi sono appassionato il Bit-Artonic, che è una cosa che dovreste provare tutti. Gintonic Fatto col Bitter, guarda, mi sono molto appassionato, Hermes non è d'accordo su questa mia scelta, però va be', io porterò quello.

**Alessio**

> Ti devi rivedere la dieta.

**Stefano**

> Io porterò quello. Ciao, ciao ciao.

**Paolo Antinori**

> Ciao!
