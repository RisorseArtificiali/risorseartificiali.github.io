---
title: "RSA e post-quantum: perché ruotare le chiavi ogni settimana"
date: 2026-12-05
layout: episode
author_profile: true

episode_number: 83
episode_type: numerato
youtube_id: d66ewqFtkqc
description: >-
  Avete rotato le chiavi? RSA e post-quantum, poi Ergo di Amazon: open weight da 1,1 trilioni, e l'RSI di Amodei e Discovery Loop.
spotify_episode_id: 14mJM4ov8iQh65CXR5vfpS
# apple_episode_url: da aggiungere post-publish Apple (T+4-24h)
duration: PT1H16M10S

resources:
  - title: "Filippo Valsorda"
    url: https://filippo.io
    description: "Sito e blog di Filippo Valsorda, con l'analisi sulla rotazione delle chiavi citata nella puntata."

header:
  og_image: /assets/images/episodes/ep83.png

categories:
  - Puntate
tags:
  - AI Engineering
  - RSA
  - Post-Quantum
  - Crittografia
  - Open Weight
  - Ergo
  - Amazon
  - Qwen
  - Mixture of Experts
  - Loop Transformer
  - RSI
  - Discovery Loop
  - Truss
  - Code Review
  - MedGemma
---

## **[00:00] RSA: avete rotato le chiavi?**

**Stefano**

> Buongiorno a tutte e a tutti, se di buongiorno si può parlare. No, scherzo. Scherzi a parte, oggi altra puntata di Risorse Artificiali. Parliamo di un nuovo attore nel mondo dei modelli, che forse così nuovo non è, ma Amazon ha mosso le pedine e di questo dobbiamo parlare, perché noi che ci occupiamo di enterprise da sempre, anche qui nel podcast, è una cosa significativa.
>
> Ma parliamo anche, torniamo un attimo sul Loop Transformer. Avete visto il mio video generato? Avete visto che bello? I nostri utenti hanno largamente apprezzato, a parte le pronunce della E della mia voce clonata, che sono d'accordo, fanno cagare, ma va beh, questo è uno di cui... No, torniamo a parlare del Loop Transformer, ma da un punto di vista diverso: di fare fine-tuning per spendere meno, eccetera, eccetera. Ma è uscito anche un modello open weight di Amazon, che è gigantesco, ma anche modelli piccoli molto interessanti. Quattro. E poi un sacco di roba medica, nel mondo Gemma. Insomma, un po' di cose da dire ci sono. Ma partiamo dalla domanda del giorno: avete rotato le chiavi?

**Alessio**

> Io, tutte.

**Paolo**

> Sì, onestamente sì. Ieri ho chiesto un assessment a Claude: se mi diceva come eravamo messi su quella posizione. E la risposta è stata anche abbastanza complicata. Non so se l'avete fatta anche voi, ma ha iniziato a cercare di spiegarmi le cose, forse contro il mio interesse, e mi stava spiegando la differenza tra chiavi di firma rispetto a chiavi di identità e chiavi di negoziazione.

## **[00:02] L'analisi di Filippo Valsorda**

**Stefano**

> Ma le chiavi, quindi: quali sono quelle più deboli, quelle di firma o quelle di identificazione? Beh, visto che ti ha fatto la lezione Claude, facciamo un breve riassunto ai nostri ascoltatori.

**Paolo**

> Allora, mi piacerebbe essere in grado di darvi una risposta, ma non sono in grado. Quello che posso darvi invece è l'input che ho usato io per averla, per quella conversazione. Perché ci permette anche di parlare di qualcuno di italiano. Non so se anche voi siete capitati lì, ma leggevo che una delle migliori analisi della situazione, che è ancora speculativa ad ora, cioè nonostante la gente si stia muovendo, nessuno ci ha detto il perché, è di Filippo Valsorda, che è un esperto di sicurezza che lavorava in Google, che poi, da quel che mi ricordo, io avevo capito che aveva deciso di lasciare per fare qualche progetto open. Probabilmente aveva portato a casa quello che doveva portare a casa, e però rimane una persona molto rilevante. Ad uno spazio, non sono sicuro se di Google o di Apple. Sapete comunque. Al di là di questo, c'è un bel articolo nel suo blog del 2 dicembre, e io vi consiglio, di non di leggerlo, di guardarlo, se ci capite, di leggerlo, se no di chiedere alle AI dei commenti in base a questa analisi, qua, fresca ancora di questa settimana. Come la mettiamo? Anche perché questa è una cosa curiosa della mia interazione di ieri con le AI. Quando gli ho iniziato a fare domande, gli ho detto: senti, mi servirà un assessment delle mie chiavi per capire cosa dobbiamo ruotare. "No, no, ma stai sereno, è tutto sicuro, non si è mai sentito di nessuno che ha mai craccato una chiave RSA." Sì, sì, appunto: siccome non l'hai mai sentito, leggiti questo articolo. Fa: "Ah, ok, no, allora forse vale la pena guardare queste cose qua." Fine della fiera, insomma. Mi ha fatto togliere una chiave da GitHub e dire di usarne un'altra, ma è solo quello, quindi tutto sommato la mia postura non era neanche terribile. Ma...
>
> E di nuovo, so che sto parlando un pochettino a vanvera, ma più per darvi l'idea: mi ha anche fatto rendere conto di una cosa lievitamente più deprimente, che io, da buon nerd che non ha letto fino in fondo la spiegazione, mi sono preoccupato della news del momento, che è le chiavi con un po' di potenza di calcolo sono crackabili e quindi si può leggere. Ma lui mi fa, onestamente: "Guarda, onestamente, quello è il minore dei problemi." Perché, cioè, lì qualcuno deve prendere un computer abbastanza potente da cercare di fare i fatti tuoi. È più facile che qualcuno entri da una delle infinite finestre aperte che di sicuro hai nella tua posizione e vada nel tuo filesystem, ti rubi assolutamente tutto quello che vuole rubare, tra cui la tua chiave, che non deve craccare: se la prende proprio, e poi esce dalla porta e tu neanche te ne sei accorto. E mi ha dato un cambio di prospettiva, devo dire la verità. Cioè, io non cerco di stare attento alle faccende, ma fino a un certo punto, e sospetto che la maggior parte delle persone sia così. Se le grosse istituzioni si preoccupano che nessuno entri se non dalla porta, bene, ma nella mia rete di casa ci sono pure troppe porte, troppi spifferi, e forse è su quelli che mi dovrei concentrare, che non sulla chiave principale.

## **[00:05] Store now, decrypt later: ruotare ogni settimana**

**Stefano**

> No, quello sì, in realtà è più sulle chiavi che usi per servizi terzi, dove tutto sommato è un po' più facile entrare. Cioè, allora, la rotazione delle chiavi GitHub, se volete evitare che qualcuno faccia cose a vostro nome, tanto per cominciare, potrebbe essere una cosa interessante. Allora, c'è anche un problema di una cosa che forse si considera poco. Prima di andare avanti, scusate per gli ascoltatori: è facile trovare Filippo Valsorda, è filippo.io il suo sito, lo trovate lì, poi da lì ci sono tutti i link. Già che ci siamo, proveremo anche ad invitarlo: lo seguo anch'io da un po', è una persona abbastanza, almeno apparentemente dai social, disponibile e aperta, però va' contattarlo. Sicuramente ci può spiegare meglio di quanto stiamo facendo noi. Però una cosa che si trascura è un po' il furto di identità digitale, perché le chiavi servono anche, soprattutto quello, a noi utenti. Poi è diversa, la chiave SSL sul sito e tutto il resto. E poi c'è un altro problema, perché se RSA diventa meno sicuro, diciamo... Ricordo che da anni c'è la pratica di store now, decrypt later, quindi moltissimo traffico è stato già salvato criptato con delle chiavi che oggi riteniamo meno sicure. Non dico insicure, ma meno sicure. Perché, tra le varie speculazioni legate al mondo delle AI... Allora, RSA è un protocollo di crittografia basato su teorie matematiche legate ai numeri primi. Non è esattamente un caso che, dopo che si è detto che Claude ha provato l'ipotesi di Riemann, che è proprio l'ipotesi sui numeri primi, facendo quel milione di righe di codice, che proprio tu, Paolo, ci raccontavi, provando diverse strade, eccetera, eccetera, si sia venuta fuori questa cosa, partita proprio dai laboratori AI. Le speculazioni dicono che dentro tutto quel marasma lì ci siano informazioni che, quantomeno se usate bene o riusate da altri modelli, magari più potenti, che al grande pubblico non sono ancora arrivati, siano in grado di settare delle condizioni di partenza che sono più vicine al minimo necessario, in senso di gradiente, per trovare la chiave. Quindi l'assunzione che si faceva prima, serve una potenza di calcolo quantica per entrare in brute force a trovare una chiave, ma se io ho una teoria che mi permette di restringere il range di ricerca, la potenza di calcolo di cui ho bisogno non è più quella quantica: è magari notevole, ma non irraggiungibile. Questo è più o meno il rumor più consistente che c'è, dopo il richiamo dell'NSA a fare la rotazione delle chiavi e passare al post-quantum. Quindi il consiglio è: ruotate le chiavi, per non saper ne leggere ne scrivere.

**Alessio**

> E continuatelo a fare, di continuo. Mi verrebbe da dire, perché quello è il problema.

**Stefano**

> E con frequenza delle settimane, non dei mesi. Perché se si è accorciato il tempo, vuol dire che se voi lo fate con una frequenza buona, la chiave è sicura in quel lasso di tempo. Più il lasso di tempo si allunga, più date tempo a chi eventualmente è interessato a fare quella cosa lì.

**Paolo**

> No, no, era quello che stavi dicendo tu nella tua, tua speculazione, che però non ho fatto caso se l'hai rimarcato. Stavi dicendo che è plausibile che quello che sia successo è che qualcuno si sia accorto che questa distribuzione random, per quanto random, possa avere degli approcci euristici per essere attaccata. E quindi, invece di partire da un brute forcing in totale, parti da un brute forcing intelligente, che rimane brute forcing, ma ti fa andare più vicino alla soluzione. Motivo per cui, o meglio, idea che fa pensare ad alcuni che questa finestra temporale suggerita di cambiarla ogni settimana possa comunque essere correlata a questo. Ovvero, se prima ci voleva tutta la vita per indovinare la vostra password, adesso magari ci vuole una settimana con la potenza di calcolo di questo periodo, o qualcosa di più, insomma. E quindi, per essere sicuri, dice, il compromesso tra la rottura di scatole di dover fare l'attività e la sicurezza di sapere che nessuno riesce a scoprire il vostro segreto, lo setta ragionevole su una settimana.

**Stefano**

> Sì, esatto, questo è il punto. Siamo arrivati rapidamente al punto a quello che ci si era sempre più o meno raccontati, no? Quando arriva il computer quantico, altro che mille anni, aiuto, aiuto, perché internet si regge su due cose: HTTP e RSA. Se una delle due cose diventa problematica, può diventare un problema. Cioè, poi adesso ovviamente l'ho buttata lì, è chiaro che non sono queste due le uniche cose e che, fatto il problema, si può trovare la soluzione. Però, a testimoniare nuovamente quanto, anche soprattutto grazie alle AI, le cose si muovano più rapidamente di quanto ci aspettavamo e di quanto forse siamo preparati. Che ci dà un gancio al prossimo argomento. Anche perché questa cosa dell'RSA, non so se voi avete altro da dire, ma non essendo noi esperti possiamo soltanto andare nel mondo delle speculazioni, come abbiamo già fatto, e prenderci l'impegno di provare ad invitare un esperto.

## **[00:12] GitHub: cosa si perde ruotando una chiave**

**Paolo**

> Io ho solo un'ulteriore piccola informazione, sempre da un esperto che ho imparato ieri dall'AI, in cui, quando sono andato a ruotare la mia chiave, mi ha detto, ufficialmente c'è... perdi una funzionalità facendo questa cosa. E quello che perdi è che i tuoi commit firmati e validati non sono più verificabili. Avevo attivato la funzionalità su GitHub qualche tempo fa, perché non so quale progetto pretendeva che qualunque contributo fosse firmato. Vabbè, fallo, chi se ne frega, le chiavi già ce le hai. Quindi era attivo. E ruotando mi fa: guarda, ruotando fondamentalmente la catena si rompe, e quindi la roba vecchia perde il certificato di sicurezza, la roba nuova lo otterrà, ma tendenzialmente hai rimosso un grado di certezza. Ok, interessante a sapersi. Mi chiedo se intorno a questa cosa insomma non si giocherà qualcosa nei prossimi mesi.

**Alessio**

> Allora, io in realtà non sono il 100% sicuro di questa cosa. Sono rimasto col dubbio pure io, ho fatto anche io la mia ricerca. Diciamo che un collega mi aveva suggerito che questa cosa si risolve dando a GitHub la chiave che tu hai ruotato e che hai ufficialmente marcato come...

**Paolo**

> Revocata.

**Alessio**

> ...revocata. Nel momento in cui tu l'hai mandata, la revoca ai key server, e rimetti quella chiave dicendo che è revocata su GitHub, non perdi, diciamo, la certificazione di quei commit, ma la chiave non è più valida. Però non sono sicuro di questa cosa estremamente.

**Stefano**

> Non puoi farne di nuovi, diciamo, non puoi firmarne di nuovi con quella chiave. Ma ecco, poi l'altra cosa, per chiudere su GitHub, ma vale sulle altre piattaforme che lo supportano: la chiave è solo se e solo se vi serve davvero, nel senso che l'autenticazione con bearer token, quella che fate con GH da riga di comando o che fate dal browser, è più sicura, perché il bearer token di suo ha una scadenza molto breve. E quindi gli esperti di sicurezza, i colleghi esperti di sicurezza, consigliano: se potete, configurate GH per fare l'autenticazione tutte le volte che riscattate il bearer token e non usate le PAT, l'autenticazione basata su chiave, perché comunque è più sicura questa cosa qui. È un po' una rottura, diciamo, quando lo fate, alla gente bisogna fargli un po' di cose per insegnargli ad usare l'autenticazione basata su chiave. Se siete dentro una sandbox, pure peggio, perché apre un browser dedicato nella sandbox. Ma si fa: io su Lince l'ho fatto e resto contento.
>
> Quindi in generale: chiave ruotata. Poi qualcuno mi ha chiesto, perché questa discussione è venuta fuori anche in un gruppo di amici su Telegram: è meglio usare un servizio di quelli che ti tengono tutte le chiavi, tipo KMS, AWS, o ce ne sono mille altri? Sì, no: forse. Quantomeno le avete tutte lì e le girate più o meno in fretta. Peraltro anche i vari Bitwarden e compagnia bella sono criptati RSA. Non lo so. Anch'io mi sono domandato anche quello. Io in questo momento uso Bitwarden anche per la chiave del numerino del garage, ma anche lì è da capire un attimo se va ruotato, se va rigenerato. Quello non me lo sono ancora posto come problema, devo parlarne con lei. Non ci avevi pensato, eh? Si vede dalla faccia.

**Paolo**

> No, io rimango... no, stavo per dirti che, a sentirti dire queste cose, più che mai mi convinco di quello che vi dicevo all'inizio: che è più facile che qualcuno indovini una mia password stupida, che non... che si faccia tutta questa fatica.

**Stefano**

> Sì, questo sì, l'unica roba magari è se le password dell'home banking, queste cose qua, le hai dentro. Ehm, io ce l'ho dentro. Così l'ho detto adesso, qualcuno cerca di sfondare il mio Bitwarden. Perfetto, bravo Stefano. Non è vero, mentivo, non le terrò mai, diciamo. Solo qua. E va bene, questa è la situazione.

## **[00:17] Amodei: RSI e la richiesta di rallentare**

**Stefano**

> Però dicevo, ci aggancia ad un'altra cosa, che è quella della velocità di sviluppo sempre più alta. E Amodei si è pronunciato di nuovo: è uscita verso fine novembre la parte 2 del suo saggio. "Rallentiamo, rallentiamo, per favore, vi prego, rallentiamo." Salvo che lui non lo sta facendo. Ma allora, noi abbiamo scherzato nelle scorse puntate perché dovevano rallentare, eccetera. Ci abbiamo scherzato un po'. È vero, Google ha messo la freccia a destra in curva, esce ogni due settimane, e a breve esce un nuovo modello di nuovo. Però, a ragione, Amodei: non è che si può fermare lui da solo, comunque c'è un business dietro, bisogna trovare un accordo.
>
> Allora lui dice, lui è estremamente preoccupato... io ho letto le 6 stamattina, velocemente, devo dire, quindi non sono in grado di sintetizzarlo, ma a grandi linee dice che la cosa che preoccupa di più è l'RSI, recursive self-improvement, perché la macchina che continua a migliorare il suo modello da sola, senza il controllo umano, o peggio in un modo che l'umano non riesce più a controllare, neanche verificare, è nella direzione in cui stiamo andando, ed è la singolarità. Cioè, proprio così come è definita, nel senso che a quel punto perde il controllo del proprio miglioramento. È la strada verso la superintelligenza, o le AGI, chiamatela come volete. Probabilmente sì, almeno quel tipo di... è giusto non chiamarla AGI, tutto sommato, anche se non mi piace il termine superintelligenza: almeno quella intelligenza, quella massima intelligenza che si può tirare fuori dagli LLM, mettiamola così, che forse non è quella che noi definiamo intelligenza piena, AGI, eccetera. Però qualcuno la chiama un'intelligenza aliena, un'intelligenza diversa, ma comunque difficile da controllare. L'abbiamo visto con i casi di Gameface, l'abbiamo visto in tanti modi. Se noi mettiamo insieme l'RSI e gli swarm di agenti, già oggi non siamo lontani. Anzi, se continuano a parlarne così, è perché probabilmente internamente lo vedono già. Io sono convinto di questo da sempre: la visibilità che ha il direttore dei laboratori, in questo caso il CEO, è ben diversa da quella che abbiamo noi. E lui dice: dovremmo fare in modo che l'ultimo modello di ogni laboratorio non possa essere usato per fare self-improvement per almeno un tot di mesi. 9 mi pare che lui proponga, 9-12.
>
> Intanto questa cosa ci dice due cose. Primo, per chi non avesse dubbi: che il loro modello interno è un pezzo più avanti di quello che rilasciano. Mythos è uscito mesi prima, e loro lo usavano da mesi, prima che arrivasse Fable. E allora Darkash, quello del podcast, che adesso ultimamente fa anche un po' di articoli suoi in cui cerca di estrapolare le cose, ha intervistato due tizi. Uno, quello che ha scritto "AI 2027, ci uccideranno tutti", poi è diventato 2040, ma va bene. E un altro che è un ricercatore di, non so più quale laboratorio, adesso non me lo ricordo e non vado a verificare, forse OpenAI, forse Anthropic, o forse Google, comunque uno dei tre, che dice: "No, sono tutte stronzate queste, non ci uccideranno tutti, miglioreranno così bene e sarà tutto bello, tutto positivo." E loro discutono tra loro. L'intervista è carina, lunghissima, andate ad ascoltarla. Lui poi sintetizza, sulla base di quello che scrive Amodei e di quello che dicono questi qua, facendo una proposta diversa, che a me è piaciuta ed è interessante come spunto di discussione. Lui dice: non fermiamoli per tot mesi, non potete usare nessun modello che non sia già stato rilasciato al grande pubblico per almeno 90 giorni, in modo che la community abbia avuto modo in qualche modo di validarlo, per fare RSI. Ed è una cosa completamente diversa: vuol dire spostare indietro di mesi. E poi il senso del suo discorso, che mi è piaciuto e condivido, è: ma scusate, state dicendo che il modello interno non lo rilasciate perché non è allineato abbastanza e può essere pericoloso dato in mano al grande pubblico, e lo usate per fare il modello N più 1, un modello non allineato? Cioè, non mi sembra una grandissima idea. Quindi insomma, più o meno la proposta è quella lì. Però in generale è un po' uno spunto di riflessione su quanto i laboratori, in realtà, internamente siano avanti rispetto a quello che rilasciano, e su quanto questa cosa qua del recursive self-improvement sia un fatto, e un fatto da tenere decisamente d'occhio. Cioè, il fatto che continuano a ripeterlo è il punto, secondo me.
>
> E non so se voi avete magari un'opinione su quello che è stato l'andamento, soprattutto di questa cosa, quanto si abbia la sensazione, non solo dei token infiniti, quando i laboratori riescono e dicono "noi facciamo tutto con le AI, mi ha scritto tutto il codice" e diceva "grazie, ci avete i token infiniti". Quella è una parte, ma l'altra parte è che la sensazione è che abbiano modelli nettamente più potenti di quelli rilasciati al pubblico.

## **[00:24] Modelli interni più avanti dei rilasci**

**Alessio**

> Assolutamente.

**Paolo**

> Quello va da sé. Nel senso, la storia c'insegna: quello è rivelato a 50 anni dopo, che non solo hanno dei modelli più potenti, ne avranno anche alcuni di cui noi non sapremo mai niente. E non è per fare conspiracy theory: appunto, basato su elementi della storia. Non so se sapete, forse ho già anche raccontato in podcast la storia della crittografia a chiave pubblica e privata. Quando c'era da dare il Nobel, l'equivalente, il premio per la scoperta degli inventori, c'è stato pochettino un caso, perché è stata assegnata a quelli che l'avevano rivelata. Peccato che poi qualcuno ha alzato la mano e ha detto: "Ah, scusate, ma noi, nei servizi segreti britannici, la usavamo da dieci anni." Cosa? Semplicemente non potevamo dirvelo, perché ci sembrava che fosse un segreto. E quindi forse non andrebbe proprio a loro, il Nobel. Ed è documentata questa cosa. Io come al solito le storie le racconto con pochi dettagli e le racconto male, ma questo è il concetto. Se quella è persino arrivata nei libri di storia, immaginate tutte quelle altre storie, lì, davvero da complottismo, di cose mai rivelate che mai si riveleranno. Quante volte siamo andati vicini a fondere il nucleare, la centrale nucleare, o quelle cose lì. Probabilmente sì, ci sono e sono in esecuzione tutto il tempo. Non dobbiamo diventare completamente conspiracy theory, ma dobbiamo avere un po' di realismo.

**Stefano**

> Sì, sì, realismo. A me quello che colpisce è proprio questo discorso di Darkash: che non sono abbastanza allineati per darli al grande pubblico, ma sono allineati per fare il modello N più 1.

**Alessio**

> Beh, bisogna dargli un minimo di credito sul fatto che probabilmente loro sanno come usarli, diciamo, correndo meno rischi. Però...

**Stefano**

> Sì, un po' di credito diamoglielo, però tutti quanti stanno ripetendo che non li capiamo fino in fondo, non sappiamo spiegare certe cose, eccetera, eccetera, quindi resta anche quell'aspetto lì. Vabbè, finita la cospira, sì?

## **[00:27] Ergo di Amazon: open weight da 1,1 trilioni**

**Stefano**

> Parliamo di Ergo, non possiamo non parlare di Ergo. Avete visto che è uscito?

**Alessio**

> Sì, ma è troppo grande.

**Paolo**

> Sì, appunto. Abbiamo visto, perché...

**Stefano**

> È open weight.

**Paolo**

> È quella roba parcheggiata davanti a casa nostra, che è comparsa dal giorno all'altro, perché è talmente grosso che non ci puoi far niente, insomma.

**Stefano**

> Allora, provocatemi.

**Alessio**

> Una provocazione, chiaramente.

**Stefano**

> Stuzzicatemi. 1,1 trilioni. Più piccolo di Kimi, tanto per cominciare, più piccolo di tanti altri usciti a trilioni, tipo quello di Meta, e di quelli di cui si sa, perché poi lascia stare. Tanto per dare qualche ordine di grandezza, perché poi... Stiamo dicendo che 1,1 trilioni è un modello gigantesco. La famiglia 6 di GPT, il Sol: i rumors lo danno più di 2 trilioni, ma è anche loop.

**Alessio**

> Mettiamola così: la provocazione nasce dal fatto che ci siamo abituati, in questi mesi, ad associare il fatto che un modello esca poi open weight alla possibilità, in qualche modo, di eseguirlo, di farlo andare in inferenza.

**Stefano**

> Sì, la community degli inferenti locali si è scagliata contro questa dimensione.

**Alessio**

> Però non è in realtà il primo.

**Stefano**

> Però fermiamoci un secondo. Fermiamoci un attimo: l'ha rilasciato chi? Amazon. Di mestiere cosa fa? Vende cloud.

**Paolo**

> Consegne regali di Natale.

**Stefano**

> Regali di Natale. Amazon l'ha rilasciato, la parte AWS di Amazon.

**Alessio**

> La parte AWS.

**Stefano**

> Cosa fa di mestiere? Vende cloud. Non vende computer, non è Apple, no? È Amazon.

**Alessio**

> Non è neanche...

**Stefano**

> Quindi, a loro interessa che voi lo facciate girare sul vostro computer a casino, o preferiscono vendervi un po' di cloud? Fatevi questa domanda. Cioè, ognuno tira l'acqua al suo mulino. Però è significativo che Amazon esca con un modello grande e performante, perché i benchmark sono ottimi, sopra quelli di Kimi, quindi appena sotto i frontier model.

**Alessio**

> A un costo, però, più basso.

**Stefano**

> Ha un costo nettamente più basso, e soprattutto controllato. Cioè, voi ve lo tirate su sulla vostra istanza di AWS, che può stare in Europa, che ha tutte le garanzie che Amazon è già capace di darvi sul suo cloud. Poi possiamo discutere se ci accontentiamo di quelle garanzie o meno, però non entriamo in questa cosa. Però oggettivamente AWS, insieme a Azure, è il cloud più usato dalle aziende enterprise. Avere un modello performante che non richiede a voi di avere delle specifiche capacità del team per mantenerlo, tirarlo su, tirarlo giù, ma diventa un servizio AWS, però è vostro, e potrebbe diventare un bel piedino nella porta che Amazon mette per l'AI enterprise. Quello che può fare Amazon, che un po' può fare Google anche se... ma, che avrebbe voluto fare Microsoft, ma tra i bisticci con OpenAI, i loro modelli, eccetera, non c'è tanta chiarezza. E poi Microsoft è in grado di recuperare in qualunque momento mettendoci una sfracchiata di soldi. Che avrebbe potuto fare IBM, che al momento non ha ancora fatto. Queste aziende qui che lavorano specificatamente nell'enterprise. È un altro mercato, non è il consumer. Però secondo me è interessante. Non so come la vedete voi, ma...

**Paolo**

> Se vuoi faccio una prova: provo a chiedere ad Alexis di dirmi qualcosa di intelligente.

**Stefano**

> Quello diventa più difficile. Io ho l'Exa Plus, lo sapete, vero? Ho l'Exa Plus, l'avevo attivato, ed è nettamente più lento. È uguale, è uguale a prima, però è più lento. Quindi è un guadagnone, insomma. Non mi risponde più.

**Paolo**

> Ne vedo...

**Stefano**

> Quando la insulto, prima mi diceva che ci restava male, invece...

**Paolo**

> Trattamento del silenzio?

**Stefano**

> Adesso fa politica del silenzio, passivo-aggressiva. Però, a parte questo...

**Paolo**

> Ottime aspettative dal nuovo modello, allora.

**Stefano**

> I benchmark sono belli. Però vediamo, insomma. Interessa la prospettiva di avere il proprio modello senza dover andare on premise, che francamente, per come conosciamo noi il mercato enterprise, un'enterprise che si mette a tirare su un LLM e aggiornarlo ogni due settimane, ma mi fatica, cioè... Quindi è uscito Ergo, molto da dire su questo non c'è, se no che, intanto, ovviamente, mixture of experts, con 55 miliardi attivi, contesto un milione, ormai questo è più o meno lo standard. Abbiamo detto l'altra volta che anche chi non lo dice è mixture of experts, ormai. Poi c'è da dire che però forse è il più grande open weight non cinese che sia uscito. Sì, credo di sì.

**Alessio**

> Sì, perché l'unico più grande è Kimi, quindi...

**Stefano**

> L'unico più grande, degli open weight, è Kimi. Sì, quello grande era 980 miliardi. Quindi sì, è più piccolo. L'altra cosa è che è stato trainato, non si sa su cosa, probabilmente su video, ma gira sia sulle TPU di Google, bene, che sui chip di Amazon. Amazon ha un suo chip, e anzi deve uscire la versione 2. E quindi è interessante anche da quel punto di vista lì.

## **[00:34] Qwen 4 35B: taglia e architettura**

**Stefano**

> Ma sono uscite anche cose open weight un pochino più piccole. Tu, Ale, ci hai dato un'occhiata? Mi riferisco a Qwen, ovviamente.

**Alessio**

> Un po', più che la news. È uscito proprio poco prima che registrassimo questa puntata. È uscito il Qwen 4 35B, mixture of experts, 3,8 miliardi attivi. Che è una cosa che la community chiedeva, in realtà, da mesi. Cioè, quando erano uscite le serie precedenti di Qwen, i tagli dei modelli rilasciati open weight erano: questo qui da 35 miliardi mixture of experts, il 27 miliardi dense, e poi quelli più grandi, va bene. Quando è uscita la 3.8, che fino a poco tempo fa era la migliore di Qwen rilasciata open weight e disponibile da scaricare e usare in locale, non è uscito questo 35B: è uscito il dense, che è stato ben ricevuto dalla community perché era fortissimo in coding quando è uscito, eccetera. E poi dopo è uscito il 3.8 Flash Next, che io cito spesso perché sembra fatto apposta per il mio hardware, che però è molto più grande, 125 miliardi, una roba del genere. E il 35B non è uscito, e tanti si sono lamentati, perché, diciamo beh, insomma, se io ho poca RAM e ho una scheda non velocissima, questo era comodissimo, perché con soli tre miliardi e qualcosa di attivi. Poi, a serie 4, era uscito il Max, che però non è scaricabile, è solo utilizzabile in cloud. Tutti che attendevano, non da mesi, da settimane la nuova versione, ed esce l'unica che non era uscita il giro prima. Quindi interessante. È un modello, da quello che ho capito, con l'architettura che era stata presentata in preview nel 3.8 Flash Next, ma più piccolo. Dai primi benchmark che ho visto su Artificial Analysis, su alcuni benchmark specifici, ad esempio quello del coding, migliora molto, al pari del 3.8 Flash Next, e in alcuni casi anche un pelino meglio. Su altre cose, mi verrebbe da pensare legate anche a quanta conoscenza può avere, visto che ha molti meno pesi rispetto a un modello grande quattro volte tanto, fa un po' meno bene del 3.8 Flash Next, ma comunque meglio del dense 27B della generazione precedente.

**Stefano**

> Questi sono i benchmark ufficiali, per dare un'idea. Quello tutto a sinistra, il blu più scuro, è il Qwen 4 35B. Il Qwen 3.8 Flash Next, che stai nominando, è quello bluino, un pochino più... quello a destra, insomma. Vedete che è paragonabile, quanto meno paragonabile: meglio su qualcosa, peggio su altro, ma di poco.

**Alessio**

> Sì, diciamo che siamo al paragonabile a un modello di taglia molto più grande della generazione appena prima, che comunque è molto interessante. Poi 35 miliardi, allora, chiaramente è ancora un po' grandino per schede consumer tipo 16 giga.

**Stefano**

> Beh, un po' sì.

**Alessio**

> Però attenzione, perché questo non è come quelli della generazione precedente, perché ha le tabelle Engram. Io mi aspetto che, se di nuovo i nostri amici di Gufo, o di altri inference engine un po' più specialistici su un determinato hardware, si mettono di buzzo buono, questo modello girerà bene anche su schede consumer non dotate di tanta RAM, tanta VRAM, perché ci sono margini di tuning, mettiamola così. E comunque tre, poco più di tre miliardi attivi, sono interessanti, perché anche in generazione mi aspetto che vada bene. Comunque già il modello rilasciato supporta MTP, quindi dovrebbe andare abbastanza bene. Vediamo. C'è già la versione quantizzata di Unsloth.

**Stefano**

> Sì, ho visto. Allora, qualche numero, giusto per quelli più tecnici, magari, che vogliono sentire. Hai già detto tu: 35 miliardi, di cui tre attivi. I layer sono 40. Usa la loro sparse attention, quindi in realtà è un mix tra sparse e linear attention, quello che avevano appunto introdotto... come i dati in 3.8 Next, che è quello che fa fare un po' il salto sul 128 head, quindi è piuttosto lungo. Che gli permette però di arrivare a un milione di token, perché fanno i blocchi un po' più...

**Alessio**

> ...di contesto.

**Stefano**

> ...grandi, esatto. E quindi comunque un modello locale da un milione di token è già solo quello di per sé interessante.

**Alessio**

> Sì, anche il 3.8 lo supporta, però di nuovo è molto più grande.

**Stefano**

> Il 3.8 Flash Next, però. Sì, esatto, perché il Next era già la versione 4 in anteprima, in buona sostanza. Ed è permesso grazie a questa modalità di attention. E poi comunque sarà anche inferenziato dai vari OpenRouter e compagnia bella ad un prezzo, immagino, irrisorio.

**Alessio**

> Risibile, esatto.

**Stefano**

> Esatto. E questo lo rende interessante anche per altre cose, perché uno dei benchmark interessanti è la gentic capability. Quindi sul nostro Hermes, o roba così, potrebbe dire la sua, pur costando veramente poco, o potendolo inferenziare in locale.

**Alessio**

> E comunque, secondo me, il motivo per cui è uscito, visto che questa non sembrava la direzione dei giri precedenti, delle generazioni precedenti, è una risposta a Inkling 2 Mini...

**Stefano**

> Mini.

**Alessio**

> ...la versione più piccola, che, se vogliamo, è andata a coprire quella zona, quel segmento del mercato che loro avevano lasciato scoperto, e quindi serviva un competitor.

**Stefano**

> E non è loop, a differenza di Inkling. Mi nominavi Inkling: non è loop. Loop, di cui abbiamo parlato la volta scorsa e di cui ho ripreso in un video generato, che sembrate apprezzare. Ho ricevuto parecchi commenti che dicevano "sì, fatelo, fatelo", quando l'ho fatto. Commenti che hanno detto "bello, bello", a parte le E. Quindi magari ne faremo altri. Potrebbe essere magari un video che spiega un po' meglio come ha fatto questo Qwen 4, ad esempio.

## **[00:41] AI Video Generator: come nasce il video**

**Alessio**

> Tra parentesi, abbiamo messo su GitHub la serie di skill per generare il video, giusto?

**Stefano**

> Sì, ho creato un progetto sotto Risorse Artificiali che si chiama, con grande fantasia, AI Video Generator. Allora, sono un paio di skill, una per installare tutto quello che serve e una per generare il video vero e proprio, e un po' di script vari di supporto, librerie scaricate, per risparmiare un po' di token. Attenzione, che è goloso, molto goloso dei token. Usate un modello...

**Alessio**

> Diciamo abbastanza resource intensive.

**Stefano**

> ...usate un modello locale, se ce l'avete, o di notte un coding plan cinese, perché se no vi brucia il patrimonio.

**Alessio**

> Io ho fatto una prova in locale, comunque.

**Stefano**

> Con Inkling?

**Alessio**

> No, credo di aver usato Qwen 3.8 Flash Next, per avere un po' più di, diciamo, conoscenza, di capacità, eccetera. Mi sono generato un filmato a partire da uno dei miei blog post su Aladino Digitale. Il risultato non è così da buttare via, mettiamola così. Non è bellissimo, perché, secondo me, il post da cui sono partito non è particolarmente verboso, ma è già sintetico di suo. E quindi dover tirar fuori un video ti porta ad aggiungere, ad arricchire su alcuni aspetti quello che c'è nel post, che è già stringato, e questo è ovviamente difficile.

**Stefano**

> No, certo: se arricchisce, fa più fatica. Ovviamente è più bravo a sintetizzare che ad arricchire.

**Alessio**

> Esatto. Però lì chiaramente fa molto anche il modello che usi. Per quello ho pensato di usare...

**Stefano**

> Allora, io l'ho provato anch'io in locale, l'ho provato con Inkling, con un video da 2 o 3 minuti, perché la mia macchina quasi decolla, tutta notte, anche solo così. Figurati se andava lungo.

**Alessio**

> Con tutto che c'è da dire. Qualcosa sul fatto della lunghezza, e poi dopo ne parliamo.

**Stefano**

> Fa un bel lavoro, Inkling. Inkling l'ho trovato bravo a fare qualcosa di prova. Lo tu che hai le risorse, se hai voglia...

**Alessio**

> Lo provo, sì, anche per capire se ci mette di più o di meno. Per generare un filmato, non mi ricordo quanto lungo, credo 7-8 minuti, una roba del genere: un'ora abbondante, e forse qualcosa di più, ci ha voluto.

**Stefano**

> No, di più. Scusa, di più ci hai messo. Io anche con modelli in cloud, beh, però i miei sono un po' più lunghi, sono sulla ventina di minuti: ci metteva 4-5 ore, adesso con le ultime ottimizzazioni ce ne mette 3, più o meno. L'ultima versione va un po' meglio, se non l'hai aggiornata.

**Alessio**

> Proverò. La cosa carina, secondo me, è guardate come funziona il progetto, perché non pensiate che sia una cosa in cui, per dire, c'è la complessità della generazione come quella dei video con i modelli di generazione video. Qui il video è sostanzialmente creato a pezzettini piccolini, da qualche secondo...

**Stefano**

> Libreria. È codice: alla fine è codice che scrive.

**Alessio**

> E quindi c'è proprio il ragionamento dell'LLM che guida tutto. È come se si generassero tante slide da mostrare in pochi secondi, e poi, per ognuna di queste, viene generato lo speech e l'animazione sotto forma di video, e poi, dopo, con tutti i tool si mette assieme il filmato. È molto interessante.

**Stefano**

> Sì, anche a me è piaciuto molto. Ho visto uno che provava una cosa vagamente simile su Twitter, mi ero messo lì per provare... quando mi è piaciuto così tanto che, appunto, ne è uscito un video che abbiamo pubblicato. Ed è un progetto questo. Visto che mi hai nominato Inkling, e i tempi: ci sono un po' di esperimenti che vanno menzionati, soprattutto su questi modelli loop, per ridurre il ragionamento, perché, essendo...

## **[00:47] Fine-tuning dei Loop Transformer**

**Alessio**

> Sì, se vuoi, per velocizzare senza perdere in qualità.

**Stefano**

> Esatto. Perché, essendo piuttosto piccoli, si fa fine-tuning abbastanza facilmente, relativamente facilmente, e in tanti hanno provato a ridurre la parte di ragionamento, soprattutto perché il loop transformer ha, tra i suoi possibili effetti, che a volte il loop li porta a generare un chain of thought che è piuttosto prolisso e che va in direzioni multiple, che poi tendono a valutare...

**Alessio**

> ...si tende a valutarle tutte e a buttarle via. Perdono i loro stessi pensieri, mettiamola così.

**Stefano**

> ...a valutarle tutte e a buttarle via. Questo per com'è trainato il modello. E quelli di Caveman, in particolare, ne hanno fatto una versione che loro dicono andare benissimo. Poi io su Caveman...

**Alessio**

> Però dicono anche che non l'hanno provata con i benchmark, quelli ufficiali.

**Stefano**

> Sì, dicono di averlo provato solo nel loro coding, eccetera. Io Caveman lo prendo sempre un po' con le pinze, perché la skill che aveva fatto tanto scalpore all'inizio, poi... ma... non è detto che fosse così migliorativa. Però lo segnalo come trend, perché non è l'unico: cioè, sono su Twitter, tutti quelli che hanno risorse hanno provato a fare questa cosa con Inkling. E tutti dicono di ottenere risultati alla fine paragonabili, o identici, come qualità, ma con molti meno token. Che è quello che hanno già detto anche quelli di GLM, dicendo: vabbè, questo intanto prendetelo così, che comunque va bene, ma sappiate che dobbiamo metterci le mani per ridurre un po' quella roba lì. Tu, Paolo, l'hai provato alla fine, GLM 5.4? O ancora no?

**Paolo**

> No, ancora no.

**Stefano**

> Ah, lo...

**Paolo**

> Perché... no, hai ragione, in realtà ho fatto... Volevo provarlo, ma, per quello che hai raccontato tu e per quello che si legge in giro, emerge che vada utilizzato per attività batch, quindi: gli dici fai sta cosa e dammi una risposta, prenditi il tempo che ti serve. E, come dicevi tu, si mangia un sacco di token, e quindi... La vera attività sarebbe: io, prima di andare a dormire, mi ricordo di dargli un job, e lui lo fa, e la mattina dopo l'ho fatto, e non ho la sensazione di essermi chiuso fuori dal mio account. Purtroppo non l'ho ancora fatta, questa cosa. Ma scusami...

**Stefano**

> Io l'ho trovato forte.

**Paolo**

> Speravo, in realtà... questa storia che vi racconto sarebbe vagamente deludente, perché speravo che questa attitudine diversa, diciamo, di GLM 5.4 lo potesse portare a dare un'interfaccia in stile Fable, Astra, quindi un modello a cui rivolgersi, più costoso, più potente, a cui fargli fare poche cose, fargli fare da orchestratore. Ho detto: forse è la volta buona. Quindi ho chiesto alle AI stessa: senti, vale la pena fare questa cosa? E mi ha detto no. Mi ha dato la risposta tipo e mi ha detto: guarda, non è il suo, devi proprio pensarla diversamente. È un modello batch, non è un modello di classe superiore da utilizzare per le risposte, per le domande difficili: è da utilizzare per le cose lunghe, più che difficili, diciamo, dove vuoi una precisione data dal tempo.

**Stefano**

> No, io l'ho trovato molto forte, ad esempio molto forte rispetto al 5.3 in brainstorming, quando lo uso per...

**Paolo**

> Quindi, invece...

**Stefano**

> ...che è la mia tesi, quella di dire "posso usarlo come Fable", diciamo, interattivo. Quando lo uso interattivo per prendere decisioni, e poi delego l'implementazione ad altri modelli, secondo me fa un lavoro magari non a livello di Fable e Astra, però almeno a livello di Sol, che comunque è tanta roba.

**Paolo**

> Ok.

**Stefano**

> Io li ho trovato forti. Poi sì, hai ragione sul batch: ad esempio, la generazione dei video, Inkling e GLM 5.4 vanno molto bene. GLM 5.3, paradossalmente, che in teoria ha benchmark paragonabili a quelli di Inkling, meno: cioè animazioni molto più semplici, qualche shift nel parlato rispetto ai sottotitoli, cioè queste cose qua, che invece con GLM 5.4 non succedono mai. Magari fa un giro in più, ci sta attento, ma fa un lavoro molto più preciso. E poi l'altra cosa su cui l'ho trovato molto bene: le review delle pull request.

**Paolo**

> Che, se vuoi, a cercare di antropomorfizzare il tutto, è coerente con il looping, ovvero: urgenza di darti una risposta statisticamente valida, ma in un tempo veloce; mi prendo il tempo di verificare quello che ti sto dicendo, e magari la verifica fa saltar fuori che la prima risposta non era quella giusta, o completamente giusta.

## **[00:52] Discovery Loop: 1,2 miliardi per agenti in loop**

**Stefano**

> Sì, sì.

**Stefano**

> Però, se parliamo di loop, dobbiamo parlare per forza, perché non c'entra quasi nulla, per carità, con il loop di cui stiamo parlando adesso, ma solo per il nome dobbiamo parlare di Discovery Loop. Discovery Loop: startup, partita, pronti, via, con 1,2 miliardi di funding. Che è facile partire così: se ce li danno, neanche noi facciamo una startup con 1,2 miliardi? Qualcosa tiriamo fuori, sicuro, anche fossero solo 1,2 miliardi per scappare alle Cayman. Però chi sono? No, perché...

**Paolo**

> Le costruiamo noi, le Cayman. Scusa: con 1,2 miliardi facciamo un'isola artificiale tra la Sardegna e la Corsica.

**Stefano**

> L'isola artificiale, come quella che hanno fatto nell'Adriatico. Non so se avete visto il film. Allora, però bisogna dire: chi è sta gente, questi quattro signori che hanno fondato...

**Paolo**

> Esatto: inizia a chi è sta gente. O quantomeno il primo nome, che è l'unico che io ho riconosciuto, al volo.

**Stefano**

> Jeff Dean, Sanjay Ghemawat, Oriol Vinyals e Quoc Le. Loro quattro sono i padri di MapReduce, Bigtable, Spanner e Transformer. Quoc Le è una delle firme del paper originale sui Transformer, tanto per... E quindi, da Alphabet, Amazon, Yann LeCun, Fei-Fei Li, eccetera, hanno buttato lì dei soldi appena nato. Noi facciamo una startup: "non sappiamo cosa volete fare, ma vi buttiamo lì dei soldi, perché sicuramente è qualcosa di buono". Fatto. E a me, invece, la cosa che ha colpito è quello che hanno fatto. Cioè, nei primissimi giorni, loro si sono scritti un version control distribuito da soli, un file system distribuito e uno scheduler di cluster, e un coding harness, che in realtà è un po' riduttivo, perché è un harness abbastanza generico che sta sopra questa infrastruttura, basato sulla collaborazione tra agenti, per, pronti via, lanciare uno swarm di 5.000 agenti di self-improvement. Così. Cinque giorni di startup, è comunque...

**Alessio**

> Beh, dai: magari le idee ce l'avevano già prima, le hanno solo fatte partire.

**Stefano**

> Sì, sì, erano già pronti, ovviamente. Però, insomma, diciamo che non è proprio da tutti quello che hanno messo insieme. E loro puntano sul looping, ma looping di agenti, non looping di modelli, per fare recursive self-improvement degli agenti, e non dei modelli. Questo si mette sopra l'RSI di cui parlava Amodei. E quindi io comincio, con quello di AI 2027, "e ci uccideranno tutti in breve". No, ci uccideranno tutti: no, comunque. Non sono un doomer, più un dreamer. Ma di certo da lì viene fuori qualcosa di estremamente interessante, o estremamente pericoloso, o entrambe le cose. Tenetela d'occhio: Discovery Loop.

## **[00:56] Truss: contract e proof al posto della code review**

**Stefano**

> Insieme cito invece, sempre perché sta tutto nel loop, un'altra società che si chiama, invece che Discovery Loop, Finite Loop, che ha creato un linguaggio per agenti. Allora, direte voi: non è la prima che ci prova? Ce ne sono almeno 10 su GitHub che hanno più di 10 stelline, più tutti gli altri di gente che si è messa a scrivere linguaggi nuovi, perché adesso, nel mondo, c'è gente che non fa più bene i linguaggi di prima... Allora, il linguaggio si chiama Truss, e prende un po' di idee da Rust, prende un po' di idee... ed è un eufemismo. Diciamo che è Rust più una cosa. Ma molto, molto interessante, che è questa: che il codice stesso ha, nell'unità atomica, diciamo la classe, poi non è necessariamente una classe, comunque l'unità atomica di codice, contiene essa stessa, nel codice, il contratto, e chi lo implementa, cioè gli agenti che lo implementano, devono fornire, sopra quel contratto, la prova che il codice assolve a quel contratto. Quindi l'idea è che il reviewer umano rivede, in review, non rivede più il codice generato, che, per quanto sia leggibile, per quanto sia modificabile, tutto, resta un artefatto secondario. L'artefatto principale è contract e proof. E quello che rivede l'essere umano è che la proof effettivamente dimostri che il contratto, che aveva scritto lui, perché questa è la parte che, pur con l'aiuto della gente, eccetera, eccetera, è la parte diciamo umana, sia effettivamente rispettato.
>
> Allora, come detto, ci sono mille tentativi di fare linguaggi nuovi: questo c'ha un'idea dietro. Se vuoi, porta lo spec driven development giù di un livello. E però sta anche dicendo: signori, del codice non interessatevene più. Smettete di fare la review del codice e rivedete soltanto contract e proof. E questo ci dice che noi siamo stati bravissimi, a inizio di quest'anno, a dire che era l'anno in cui morivano le code review. Bravi, bravi, bravi. Faremo ancora la puntata delle previsioni, sappiate. I miei colleghi sono spaventati da questa cosa, perché prevedere oggi ci vuole la sfera di cristallo, ma noi ce l'abbiamo. Vedete che abbiamo previsto questa cosa? Stelline, campanelline, mi raccomando: condividete, fate un reel di questa parte e dite a tutti quanto siamo bravi.

**Alessio**

> Fatelo voi il reel, invece di farlo fare a noi.

**Stefano**

> Fatelo voi, perché io non ci sbatto di farlo. Fate voi il reel, estraete pure liberamente i nostri video. Non cambiate quello che diciamo. Opinioni? Voi lo usereste, un linguaggio diverso, perché più agentico, o restate affezionati al vostro linguaggio X o N linguaggi? Io ne uso più di uno, ormai, ma...

**Paolo**

> Allora, io... la prima osservazione è: prima che tu lo mettessi in scaletta per questa puntata, Truss, io avevo scoperto lo stesso concetto per caso, guardando un altro video, ma con un altro linguaggio, su GitHub, chiamato Band. E ho detto: ah, dai, è una cosa nuova.

**Stefano**

> Ah, può essere. Ok.

**Paolo**

> La tua, guarda, stessa idea, da quel che ho capito. Poi ci saranno delle differenze, ma l'idea è: sposta a livello di linguaggio la possibilità di una verifica formale, dall'esempio di Lean, usato per la matematica, per quelle cose.

**Stefano**

> È esattamente lo stesso punto da cui partete.

**Paolo**

> E quindi ho detto: vabbè, dai, ok. Mi sembrava ancora una cosa emergente, adesso. Insomma, c'è più che una spike, ed è easy. E quando tu hai chiesto "lo usereste una roba di questo tipo", la mia risposta è: no, probabilmente no. Ma perché non sono convinto che i modelli frontier là fuori siano già stati trainati su questo corpus di informazioni. Quindi in teoria devono impararselo sul momento: dagli il tempo di impararlo, e poi dovrebbero iniziare a farlo bene.

**Stefano**

> E però questo è Rust più spec driven: per questo è capace... siamo capaci.

**Paolo**

> Ok. In quel senso, ok. E poi, però, in realtà, la generalizzazione della domanda "useresti un linguaggio che non sai maneggiare, per farlo?": sì, assolutamente. Tutto l'anno che sto scrivendo codice, ci sto scrivendo, che sto pubblicando codice in linguaggi che io non so leggere.

**Stefano**

> Corretto, corretto. Anche io. Ma allora, "non so leggere"... io su questo non sono d'accordo, ecco...

**Alessio**

> Diciamo che non so scrivere, sicuro.

**Stefano**

> ...che è diverso. Io, a leggerli, se voglio, li so leggere tutti. Poi che io non li legga, a volte, è una scelta deliberata. Però noi, con così tanti anni di esperienza sui linguaggi, qualunque linguaggio ti mettono in mano, lo guardi, lo guardi: prima un po' così, poi ti giri di là e dici "forse ho capito". Però, bene o male...

**Alessio**

> Magari non capisci tutto, però hai un'idea, te la fai dai.

**Stefano**

> Ho un'idea di cosa fare, la fai. Poi, dopo, non sei in grado di...

**Paolo**

> ...e non... non...

**Stefano**

> ...dire che questa roba è sicura, efficiente. Questo, no.

**Paolo**

> Non sono sicuro di essere in grado di leggerla. Ma questo esempio che avete fatto mi ha fatto venire in mente una cosa che mi è successa ieri, l'altro giorno, in cui stavo, per caso, guardando le esecuzioni, il log della gente che mi stava dicendo... mi stava fixando, credo, un hook o qualcosa del genere. E a certo punto ho deciso che facevo un'espressione regolare, e mi è comparsa l'espressione regolare sullo schermo. E io sarò fatto strano, ma mi hanno sempre divertito le espressioni regolari, roba che normalmente le persone non dovrebbero leggere, le... l'esempio...

**Stefano**

> Sei fatto strano.

**Paolo**

> ...di cose che uno non dovrebbe mai leggere. Le espressioni regolari, io ogni tanto le leggo. E ieri mi sono messo e l'ho letta, e mi sono proprio detto: chissà se sono ancora capace di leggerla. L'ho letta e l'ho capita. Non era difficilissima, però c'era un po' di escape sulle parentesi, sui punti, le solite robe: non sei mai sicuro. E quindi capisco, da un lato, l'attrazione di dire "ah, rifare cose che un po' non facevo a mano": mettersi a fare i tortellini, i ravioli, una roba così. Che lo fai quando hai voglia di immergerti nell'esperienza, non perché sia ragionevole farlo il giorno d'oggi. E quindi l'ho fatto, con quell'espressione regolare. Però devo essere strano.

**Alessio**

> Invece, piccola divagazione. In realtà, credo... parlando di espressioni regolari, giusto l'altro giorno mi sono divertito a constatare una cosa. Stavo chiedendo delle cose all'agente e c'erano dentro delle parole in francese, dei nomi francesi. E chi sa il francese? Io non mi annovero tra coloro che sanno il francese, però sai che spesso ci sono accentate, e il fatto che l'accento sia grave o acuto fa tutta la differenza del mondo, cosa a cui noi italiani siamo un po' meno abituati. Evidentemente i modelli ormai sono sufficientemente capaci da capire che tu potresti starti sbagliando, diciamo, nello spelling, nell'usare un accento piuttosto che un altro. E io gli dicevo: cerca una certa parola, per dire biblioteca, e lui ha capito che magari non l'avevo scritta giusta. E quindi, nel fare la ricerca, poteva essere scritta sbagliata nel testo: ha tolto le lettere accentate nel costruire la sua espressione regolare per fare la ricerca, senza che io gli dicessi niente, chiaramente, di modo tale da riuscire a pescare davvero quello che gli serviva. Cosa che mi ha colpito.

## **[1:05] MedGemma 2 e CellGemma di DeepMind**

**Stefano**

> E immagino. Allora, andando in chiusura, cose un po' meno nostre, ma che secondo me vale la pena di segnalare. Perché, sapete che ci teniamo sempre, e che le AI debbano servire a migliorare la ricerca, soprattutto quella che serve all'uomo: medicina e biologia. Lui viene da lì e questo, giustamente, gli interessa, ma anche perché è dove davvero può aiutare, per davvero. Sono uscite due cose interessanti da DeepMind questa settimana, tutte e due basate su Gemma 4. Sapete che Gemma 4, che è il loro modello open weight, è stato espressamente pensato, loro l'hanno detto tante volte, per essere facilmente tunabile su casi o su domini specifici. Sono uscite due cose. Una che si chiama CellGemma, che è molto interessante, per quello che capisco io e quello che mi hanno fatto capire, perché simula le reazioni delle cellule a certi principi attivi dei farmaci. Questa cosa qui permette, in simulazione, diciamo pre-vitro, pre-pre, ma già di ridurre tantissimo il campo delle cose che possono funzionare. Questa cosa qui, per le farmaceutiche, è estremamente interessante. Esistono già modelli che fanno queste cose, in parte, sempre di Gemini, dalla famiglia, diciamo, Gemini o comunque Alpha. Questo però è relativamente piccolo, ed è rilasciato anche alla ricerca universitaria, è open, e quindi permette di farci altre cose.
>
> Accanto a quello, altrettanto significativo, è uscito invece un altro che si chiama MedGemma 2, perché esisteva già la versione 1 di questo, che è un modello Gemma 4 di nuovo, fine-tunato per l'ambito medico, inteso proprio come anamnesi e diagnosi. Per cui la proposta che fanno è quella di avere un modello specializzato per i medici, per affiancarli in fase di anamnesi e diagnosi. In questo senso Gemma 4, che ricordo essere omnimodale, è interessante anche per quello, perché può prendere il parlato dell'anamnesi e aiutare il medico a collegare i puntini. Non fa la diagnosi, ovviamente, direttamente: non stiamo dicendo che sostituisce il medico, eccetera, eccetera, ma che potenzia il medico. La medicina di base si basa sull'esperienza del medico, la capacità di unire i puntini in fase di anamnesi, almeno per molte discipline, quelle dove ci sono meno dati oggettivi, chissà, virus piuttosto che... Avere una conoscenza potenziata e una capacità di unire i puntini potenziata può essere decisamente un bene.
>
> Io rilevo che, per tutti questi settori non informatici, ci sia ancora uno scoglio da superare, che è quello della user experience. Cioè, il medico che si aggiorna costantemente il Gemma, il MedGemma, e sa come metterlo, come farlo girare, eccetera, eccetera: non ce lo vedo. Però...

**Alessio**

> No, serve comunque sempre la figura...

**Stefano**

> ...però, magari, tutti gli ingegneri medici che stanno uscendo dal Politecnico potrebbero fare delle startup su questa cosa, ad esempio, piuttosto che altro. Cioè, sicuramente dà una possibilità. Poi siamo in ambienti regolati, ci vuole sale, eccetera, eccetera, eccetera. Questa è una premessa che vale per tutto. Però comunque comincia ad esserci molta proposta in quel senso, e io la ritengo promettente.

**Alessio**

> Mi sembra che, quando siamo stati alla conferenza a Lugano qualche settimana fa, parlassimo di un argomento simile, perché c'era una persona, non ricordo il nome, mi spiace, che presentava proprio su un argomento legato al medical e intelligenza artificiale. Io e te discutevamo di quale sia il percorso di carriera per arrivare a lavorare in questo ruolo ibrido. Io ti dicevo che, secondo me, non è per chi è già nell'ambito medico: è, o, per una figura che arriva adesso sul mercato, o qualcosa del genere.

**Stefano**

> O gli ingegneri medici. C'è questo indirizzo.

**Alessio**

> Perché il professionista sanitario, ormai, è troppo dentro, troppo preso dalle sue cose, per avere l'incentivo a spendersi sul lato informatico, secondo me. Informatico, di ricerca, intelligenza artificiale.

**Stefano**

> Sì, sì, sono d'accordo. E comunque, visto che magari l'anno prossimo... a questo punto siamo a dicembre... proviamo a impegnarci un po' di più con qualche ospite. Se è medical e AI l'argomento che interessa questa persona, comunque la possiamo provare a recuperare. Poi non è detto che abbia voglia di parlare in un podcast, perché non è per tutti, anche se questa stava su un palco, quindi magari è già più predisposta di altri. Fateci sapere nei commenti, che sono sempre troppo pochi, se l'ambito medical è una cosa che vi potrebbe interessare. Siamo all'ora 11 e forse dobbiamo chiudere. C'era altro da dire? Io ce l'avevo un'altra news, che era quasi una curiosità: quelli che stanno cercando di fare il set comune del training dei modelli. L'idea in sé è bella, ma al momento, ho guardato, la curva è piatta, e quindi forse l'idea è buona, ma non hanno abbastanza adesioni, non so. Comunque questo. Altro?

## **[1:12] Modelli di traduzione Google e Pixelboard**

**Paolo**

> L'unica cosa veloce: che è stata rilasciata questa settimana una serie di modelli di Google orientati alla traduzione. Io ho letto un pochettino, per vedere se c'era qualcosa da raccontare, e no. Nel senso che il messaggio più interessante è raccontare il fatto che Google ci si sta dedicando, che sta entrando un po' in competizione coi lab concentrati su quelli, tipo ElevenLabs e vari, e quindi è riuscita a buttare fuori dei modelli per cui la latenza si è abbassata, e la prima risposta che ti arriva arriva molto più in fretta. Fino a poco tempo fa, uno doveva fare una scelta: voglio un modello bravo con la voce, o che mi risponda molto in fretta, ma che magari mi dica delle cose meno giuste, o invece ne voglio uno intelligente? Google sta un pochettino unendo i due mondi. Non si sa se con un modello singolo o con un'architettura del software per far fare a due cose diverse, due percorsi diversi. E sta funzionando, e sembra che stia funzionando, stando ai benchmark. I benchmark sono una cosa, ma chi se ne frega.
>
> Io però posso testimoniare, magari anche tu, Stefano, perché ti ho rotto le scatole di provare: se per caso qualcuno di voi ha un Pixel, o fa delle cose che non dovrebbe fare con il telefono e fa finta di avere un Pixel, la nuova tastiera Gboard di Google, la Pixelboard specificatamente, ha un modello nuovo per la conversione vocale in testo. E funziona molto bene, sensibilmente bene, da farci caso. Però questo è ancora, diciamo, qualitativo. La cosa inequivocabile, quantitativa, è che la risposta che vi arriva è istantanea. Io ci ho fatto caso: lo sto usando tantissimo quando cammino, perché parlo, lui prende la risposta, batto gli occhi, riapro, e la risposta è lì nel testo. Fa la cosa che fa Antivocale, che ci vuole un minuto: Google la fa in un istante, e la fa bene. Quindi arriverà, diventerà trasparente questa cosa, inevitabilmente diventerà...

**Stefano**

> Sì, sì.

**Paolo**

> ...comoditizzata. Ma ci si sta dedicando, e si vede già oggi.

## **[1:14] Occhiali Samsung e saluti**

**Stefano**

> Beh, sai la mia speculazione: che cosa vuol dire questa cosa, che ci si sta dedicando? Cioè, il sottotitolo: occhiali Samsung, occhiali Samsung, occhiali Samsung.

**Paolo**

> Sì, è legato anche questo: che il rilascio era di inizio novembre, quello degli occhiali, per quanto quelli famosi, con Warby Parker e così. Io rimango scettico dei prodotti hardware di Google, che scompaiono dal mercato quando loro se ne stufano. Quindi...

**Stefano**

> Però questo è Samsung, non è Google.

**Paolo**

> Vero, vero.

**Stefano**

> Che invece Samsung, devo dire, sul hardware non lavora male.

**Paolo**

> Vero, vero.

**Stefano**

> Se fosse stato Google, basta: io sono scettico. Però, se è Samsung, il prodotto probabilmente può funzionare. Va bene, chiudiamo, che siamo già lunghi. Stelline e campanelline. L'ultimissima cosa che devo dire a voi due è che continuo a ricevere commenti e minacce di chi sa che abbiamo promesso una live e non la stiamo facendo. Ricevo minacce personali: ho due qua fuori di casa che mi aspettano tutte le mattine. Quindi dobbiamo trovare un momento per fare una live. Non l'ho ancora condiviso con i miei colleghi, ma magari la settimana prossima, quella dopo, potrebbe essere buona, pre-Natale. Va bene. Ciao a tutti, grazie.

**Paolo**

> Ciao!

**Alessio**

> Ciao!
