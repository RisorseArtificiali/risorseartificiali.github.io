---
title: "La prima LIVE: local AI, coding e architetture"
date: 2026-12-19
layout: episode
author_profile: true

episode_number: 86
episode_type: numerato
youtube_id: CEGhP9sn0ak
description: >-
  Prima diretta nella storia del podcast: due ore tra harness AI, local AI
  e agenti, con le domande della chat a scrivere la puntata.
spotify_episode_id: 5Z5dtdSjmVyFIhRZCsLW7P
# apple_episode_url: da aggiungere post-publish Apple (T+4-24h)
duration: PT2H1M

header:
  og_image: /assets/images/episodes/ep86.png

categories:
  - Puntate
tags:
  - prima-live
  - agenti-ai
  - local-ai
  - harness
  - ai-engineering
  - backlog-md

---

## **[00:00] Prima LIVE: Mistral e le domande della chat**

**Paolo Antinori**

> Senti Stefano, però fai quella cosa che piace a me che fai tu all'inizio che dici questa sarà una puntata bellissima, parleremo di questo, di quell'altro.

**Stefano**

> questa
>
> sarà una puntata bellissima e risponderemo le vostre domande che saranno numerose. Ecco questo è il fine. No allora a parte questo che sì ci piacerebbe rispondere le vostre domande intanto ciao ciao a tutti quelli che salutano. No però allora ci sono tantissime cose di cui parlare che sono successi in settimana e le possiamo anche un po' toccare tutte ma partiamo dall'ultima forse almeno nell'elenco.
>
> poi ci torniamo. Uscito Mistral nuovo, non se avete visto, mi ha subito pingato...

**Alessio**

> proprio un minuto prima della puntata.

**Stefano**

> sì sì un'oretta prima

**Paolo Antinori**

> cui tu decide...

**Stefano**

> della puntata, infatti un

**Paolo Antinori**

> NICU-

**Stefano**

> possibile ospite di me, di cui di solito dico male sì, se no...

**Paolo Antinori**

> Tu di solito sei un gran fan, spendi di solito un sacco di
>
> ottime parole per Mistral, vero?

**Stefano**

> Esatto, però i benchmark qua sono notevoli. la prima volta che vedo dei benchmark interessanti anche su modelli piccoli. di mistra c'è da dire che almeno i precedenti non erano dei gran modelli, ma almeno erano onesti. Anche i benchmark facevano schifo, che si presentavano con dei benchmark buoni e poi lo provi non funziona.
>
> si... proprio brutti i benchmark, brutto tutto, invece questi benchmark sono notevoli anche abbastanza...
>
> dire. Interessante anche per le dimensioni, no Ale?

**Alessio**

> Sì sì, facciamo
>
> una cosa visto che non facciamo mai la live, c'è una domanda chiede da dove siete connessi pure a curiosità, parte da casa ma quello è abbastanza chiaro,

**Stefano**

> è abbastanza evidente

**Alessio**

> no vabbè io sono vicino a zona labarese.

**Stefano**

> Io non lo dico perché è venita a prendermi secondo me. Allora, però dico, no, Paolo, di tu, poi dico io dove sono connesso e poi dico

**Paolo Antinori**

> Io sono Anovara.

**Stefano**

> un'altra cosa. Io sono da Cremona e ricevo un sacco di mail con un sacco di richieste in questo periodo tantissime. Allora, io ricevo volentieri quelle di gente che si autoinvita in puntata, che mi propone progetti nuovi, interessanti, eccetera.
>
> Tutti quelli che mi chiedono di revisionare libri, fare pubblicità, un assessment, fare gli consulenti, eccetera, tutto gratis, sappiate che io gratis faccio solo il podcast, l'ho detto. Poi dopo, se volete contattarmi in altra maniera parliamone, però basta con queste richieste di mi fai un favore, no, basta favori, grazie. Adesso parte gli scherzi, io sono da Cremona.
>
> È vero che ricevo un sacco di posta così perché c'è la mia mail in resorceartificiali.com e cominciamo ad avere un po' di esclusione.
>
> Allora, domanda, domanda...

**Alessio**

> Comunque no, aspetta,
>
> vado a finire sul discorso di Mistral.

**Stefano**

> No, c'è domanda? No, vai vai vai, finiamo il discorso. Sì, ma facciamo casino come al solito.

**Alessio**

> No, Mistral, detto che letteralmente ho letto soltanto lo specchietto dei benchmark che mi hai mandato tu alle 7.04 di stasera, che io ho visto alle 9.04, cioè tre minuti fa.
>
> 95 billion quindi con 100 giga di memoria lo tiriamo su, adesso non ho guardato come fatto questo modello però funzionerà bene nella stessa categoria di Q380 flash next ma a guardare i benchmark sembra fare molto meglio su tutto e vediamo

**Stefano**

> No,
>
> assolutamente. Infatti io sono colpito piacevolmente, spero che sia vero anche perché, spoiler, mi arriva un computer uguale a quello di Alessio e sono pronto giocare anch'io. Per cui se c'è un modello nuovo che gira su quel computer è interessante. Vedo che la domanda ce la fa mia nipote. Purtroppo è così.
>
> mio nipote e a cui ho appena mandato un link, se vuoi venire a farla così dal vivo, ti aspettiamo, sennò la leggo. Lì mi si o no.

**Paolo Antinori**

> e
>
> ci recita anche la poesia di Natale


## **[04:40] Costruirsi un harness da zero: ha senso?**

**Stefano**

> Si recita la poesia di Natale e... sì, sì, Vediamo se arriva... Non può, scrive in privato, non può. Allora, svegliamo questa cosa. In realtà, Mike Di Prisco, Cadivian 94, che magari qualcuno conosce su LinkedIn, è mio nipote. Lui nega, ma io continuo a sostenere che è mio nipote in tutti i gruppi a cui partecipiamo. Chissà chi avrà ragione.
>
> Comunque ci chiede se ha senso costruire un harness oggi perché si fa molta fatica. A chi lo dice? A chi lo dice? Sì, me sensi che sto facendo quello. Allora, ha senso o non ha senso? Dipende, come sempre. Fare un harness oggi non da zero forse, però costruire a
>
> qualcosa che esiste? Assolutamente sì. Domain Specific Harness, hanno un nome, quelle cose lì, o Domain Harness. E se il vostro vendor di Harness fa un buon lavoro, dovrebbe essere fattibile farlo. Tu hai nominato Claude, Paolo ti può raccontare di quanti hook e magie ha fatto intorno il suo di Claude.

**Paolo Antinori**

> proprio mentre mi
>
> sto versando la birra e non stavo ascoltando assolutamente niente

**Stefano**

> mentre ti stai versando la birra così non
>
> bevi.

**Paolo Antinori**

> No, non lo so, devo dire la verità, mi hai distrato quando hai detto il tuo vendor di Arnes. Non ero neanche sicuro di che concetto intendessi con il tuo vendor di Arnes.

**Stefano**

> Lui
>
> cita Cloud, Cloud Code in una fatispecie, come Arnes, un generico Arnes, Cloud Code indubbiamente, però l'Arnes inteso come, abbiamo già detto, imbraccatura, però la traduzione letterale a me fa schifo, mi piace più impalcatura intorno a quello. Allora, costruire da zero loop tool, eccetera.
>
> vale la pena o non vale la pena, dipende da cosa ci devi fare. Di base lascialo fare ad aziende grandi che hanno un team da 65 persone minimo da mettere lì per dire un numero a caso.

**Paolo Antinori**

> sapete che c'è un detto nell'informatica che dice che ognuno dovrebbe... come?

**Alessio**

> Quello delle pizze?
>
> Quello del numero di persone che mangiano la pizza?

**Paolo Antinori**

> però sono affascinato adesso

**Stefano**

> No?

**Alessio**

> Dai, vai avanti, avanti.

**Paolo Antinori**

> No,
>
> c'è un dato di informatica che dice che ogni ingegnere dovrebbe almeno una volta scriversi un suo linguaggio da zero Corollario non significa che ogni ingegnere dovrebbe usare il linguaggio che si è scritto Quindi in quest'ottica, esempio io lo citerei per dire che probabilmente può avere senso curiosare, giocare e scriverti il tuo Poi non è detto che necessariamente diventi di produzione
>
> anche perché verosimilmente se hai un caso d'uso per scriverti o qualunque sussia poi magari non ti preoccupi di far sì che assicurarti che il tuo harness funzioni su Windows, su Mac, su... S400, su quel cavolo che lo vuoi far girare sull'iPhone quindi se tu hai un caso d'uso per ottimizzare la tua faccenda può aver senso io obiettivamente oggi come oggi non lo vedo ma
>
> il fatto che io non lo veda non è un motivo per qualcuno più sveglio di me di andare a sperimentare a fare qualcosa. La domanda è interessante se vuoi per chiederci che cosa avevi in mente nel senso quale funzionalità di un harness ti sembrano che non ci siano, che non ti soddisfino e pensi che possa valere la pena andartela a modificare per le tue esigenze? Perché mi viene da ipotizzare che è possibile che in base alla risposta a questa domanda
>
> ti si possa indirizzare verso, guarda che quello che descrivi è nascosto qui, mezzo fatto così, mezzo fatto così, basta un prompt. Che non significa che sarà sempre così la risposta, oltre al fatto che aumentano le piattaforme, le interfacce, i sistemi, le modalità di usarli. Quindi ci sta che ci siano ancora cose da scoprire, che tutti quanti ci dovevamo mettere a fare e sono convintissimi.

**Stefano**

> Intanto ci sono delle domande anche su LinkedIn che non appare qua abbiamo scoperto che non appare su Riverside perché ho appena aperto con dei LinkedIn e visto delle cose che non avevo visto di qua e ci chiedono quale pc è in arrivo me quale hai tu Alessio

**Alessio**

> Beh allora ti dico che cosa ho io più quant'altro è simile a quello che hai preso tu Il mio è un pc con AMD Strix Allo il 395 quindi quello uscito un anno e mezzo fa, cosa così, perché adesso c'è una versione più nuova e con 128 giga di memoria condivisa
>
> è saltata sulla scheda insieme al processore e tutto il resto però questo è by design perché è una memoria relativamente veloce eccetera io ho quello di framework che forse qualcuno conosce è una specie di mini a metà strada tra un mini pc e un mini desktop per capirci come è formato
>
> particolarmente silenzioso e non scadda, mi ci trovo bene. Quella versione che ho io, in realtà adesso è sold out, quindi Stefano Boni ha preso una

**Paolo Antinori**

> hai cercato di vendergli il tuo usato

**Stefano**

> Sì, io presevo.

**Paolo Antinori**

> come un vero amico?

**Alessio**

> No, non ci penso neanche di vendere quel mio.

**Stefano**

> Io ho preso quella di GM Tech, credo che si chiami, Tech sì. Vabbè, insomma il prezzo non è un segreto, è intorno ai 4000 euro più o meno, oggi dico.

**Alessio**

> che non è quello che ho pagato io, per fortuna.

**Stefano**

> Esatto, che lui aveva pagato meno perché sapete che le RAM tendono a scarseggiare, poi come già da tante volte arriveremo al momento in cui ne avremo troppe e non sapremo più cosa farci, non dici te RAM però, al momento è così.

**Alessio**

> E tra l'altro non solo la RAM
>
> lasciamo interrompere, i dischi perché comunque col fatto che la tecnologia ormai

**Stefano**

> E perché son Rama ormai?

**Alessio**

> è la stessa, un disco da 2 Tera di quelli NMV, come che aspettate si chiamano, 500 euro, li costa.

**Stefano**

> Sì, infatti

**Paolo Antinori**

> ma
>
> visto che

**Stefano**

> io presco un due tera.

**Paolo Antinori**

> visto che siete nerd e vi state bullando di essere nerd spiegate a tutti quanti quella roba che avete spiegato a me dell'interfaccia extra che hai che hai flaggato nell'acquisto che magari è utile gli altri non lo sanno

**Stefano**

> Okulink.

**Alessio**

> a
>
> cui l'inca se

**Stefano**

> Sì, alcuni di questi PC con AMD hanno un'interfaccia aggiuntiva che si chiama Okulink che è un USB o steroid praticamente per collegare direttamente il PCI del PC a qualcosa di esterno ovvero una
>
> ad esempio una scheda

**Alessio**

> ad esempio una scheda video discreta esterna

**Stefano**

> video esterna volete mettere una Nvidia accanto quella che ha già la GeForce che c'è già nel pc potete farlo e potete anche collegare più di uno di questi computer se ricordo bene c'è qualcuno che ci ha collegato anche il DigiX Park, quello di Nvidia
>
> potete fare una sorta di cluster di questi super mini bc non credo apple però non sono sicuro non sono un espertissimo ancora almeno e

**Alessio**

> Allora, per l'inferenza questa cosa è potenzialmente interessante o quantomeno lo era fino a...
>
> perché uno dei punti deboli di questo computer è che ha tanta memoria ma non è proprio al pari di una GeForce di quelle 5090
>
> capacità di calcano e questo si sente soprattutto in pre-fill e quindi ci sono possibilità di sostanzialmente dividere il carico far fare più pre-fill alla scheda video esterna e generazione al resto. Così di questo genere c'è un progetto di cui abbiamo parlato mi sembra un po' di tempo fa che si chiama Lucebox che fa proprio una roba di questo genere con schede video esterne e md
>
> e vendono addirittura un hardware già messo assieme con la parte esterxale, la parte scheda video esterna già tutto pacchettizzato per beni con i modelli pensati apposta per fare questa cosa eccetera

**Stefano**

> Adesso se tutto va bene tra poco viene qualcuno a raccontarci un po'

**Alessio**

> Te lo fai in casa, sì.

**Stefano**

> di più di queste cose qua. non è questo, questo è mio nipote,

**Paolo Antinori**

> inesettibile esigenza

**Stefano**

> ciao,
>
> ciao, mio nipote è riuscito

**Alessio**

> Ciao!

**Stefano**

> a venire, va che bello!

**Michael Di Prisco**

> Mi sono infilato
>
> in puntata e come vedete sono stato spostato in cucina.

**Stefano**

> Spiegaci meglio cosa volevi sapere da noi, caro nipote.

**Michael Di Prisco**

> Allora, intanto mi fa piacere scoprire che c'è un altro Novarese qui dentro. Ma... Sì, sì, si, provincia. Ma... Sì, sì, spero che mi si senta bene, perché devo tenere bassa la voce. Io, quello che intendevo prima,

**Stefano**

> Sì sì no, non ho tanti senti.

**Alessio**

> meglio di noi

**Michael Di Prisco**

> e mi trovo molto con quello che diceva, se non ricordo male, Alessio prima sul fa... No, forse era Paolo che lo diceva sul fatto che ogni sviluppatore dovrebbe crearsi il proprio linguaggio. Lo stesso l'ho visto sull'Harness, cioè sono partito con...
>
> questo side project con un paio di colleghi e abbiamo cominciato tra virgolette da zero modello a parte perché abbiamo utilizzato l'ama.js nello specifico e siamo partiti da zero cioè process, read-align, std in std out, while true tu due punti scrivi, agente due punti risponde, tolto il thinking ti risponde fare cose e poi abbiamo cominciato a metterci i tool olama
>
> permette nativamente l'inserimento di questi tool, questo è aiutato e si aggiunge gente... ciao Ivan!

**Ivan Fioravanti**

> Ciao a tutti!

**Stefano**

> Sì, sì.

**Alessio**

> Ciao!

**Ivan Fioravanti**

> Che onore essere qui con voi!

**Stefano**

> Ciao Ivan, ciao. No,

**Michael Di Prisco**

> Pini off!


## **[15:55] N8N, domain harness e il mondo embedded**

**Stefano**

> che onore nostro! Torniamo alla local AI, poi lasciamo finire un attimo, o che c'è una domanda? C'è una domanda, una considerazione in realtà.

**Michael Di Prisco**

> e quindi ho cominciato a creare questi tool
>
> e ci ho messo credo 40 minuti per far funzionare un tool semplicissimo come qual è la data di oggi, ecco la data di oggi, ora dimmi l'altro ieri, ecco li già mi sono impantanato, ho dovuto chiedere a Cloud Code di aiutarmi, cioè la complessità nel fare un harness e quindi intendo proprio appunto da zero non prendi Cloud Code, li metti dei rules, gli hook oppure con Pi che so essere molto più free da questo punto di vista.
>
> Ma mi chiedo, voi vedete dei casi specifici in cui questa cosa può essere sensata appunto da zero? Cioè al giorno d'oggi con società come Antropiche che magari hanno 50-100 persone che lavorano su quello, magari anche solo 10 che però lavorano su quello quotidianamente, vale la pena?

**Alessio**

> e il loro modello di prima.

**Michael Di Prisco**

> e lo basso

**Stefano**

> Allora, posso risponderti? Io spero perché mi insi guadagno la pagnotta, così. Però, no, allora, non posso dire molto. Però, oggettivamente lavoro per una società di quella dimensione che hai nominato e quindi per noi si ha senso, ci sono casi specifici, eccetera eccetera. Farselo in casa da zero, o beh, ci sono tentativi, ci sono...
>
> esperimenti vari proprio in questi giorni è uscito quello di N8N che adesso stavo cercando il link ma poi mi spiace di non vederlo in faccia dopo cerco il link, vediamo se lo trovo così, no però se faccio controlezza nella finestra giusto aiuta ok,

**Alessio**

> te lo cerco io va che dovrei averlo nel...

**Stefano**

> mettilo nella chat una volta tanto che possiamo veramente condividere i link non che lo diciamo e poi non lo mettiamo mai nella descrizione

**Michael Di Prisco**

> e poi non lo fate. Esatto.

**Stefano**

> Almeno così c'è davvero il link.

**Alessio**

> Eccolo, nota.

**Stefano**

> È uscito oggi, giorni, questo qua di N8N, anche loro sono un'azienda di una certa dimensione che faceva quello di mestiere, ha delle belle idee oggettivamente. È il mio focus principale dagli ultimi dieci mesi, dell'Harnes. Quindi...
>
> Non lo so, forse farselo da zero in casa un'azienda di 20 persone, no. Anche se io ho scritto in newsletter che chi controlla l'Harnes controlla la personale G.I. e continua a essere convinto di questo. Quindi chi vuole fare oggi un prodotto fuori dai grandi laboratori o fa local AI?
>
> o fa un harness, cioè non è che può mettersi a fare da zero un modello dove vai a farti da zero un modello di che risorse hai bisogno.

**Michael Di Prisco**

> forse forse è una scala
>
> differente cioè magari all'inizio ci si poteva anche fare il modello poi quello è diventato troppo costoso quindi ci si poteva fare l'harnes ora pure l'harnes è costoso

**Stefano**

> oggi impossibile oggi
>
> anche l'arnese è oggettivamente costoso questo è vero ma
>
> vale la pena se hai un caso specifico se puoi farlo con qualcosa che esiste già no se però hai un caso d'uso estremamente specifico che ne so devi controllare tutte le sp32 che paolo ha in casa ti fai un arnes per che controlli sp32 magari su

**Michael Di Prisco**

> Chiarissimo.

**Stefano**

> un caso specifico sì oppure qualcosa che giri su cose molto piccole a me viene in mente adesso il mondo embedded
>
> cioè i vari P5 eccetera eccetera piuttosto che SP32, esagero ma diciamo chip piccoli, allora fare un harness che giri lì e usi modelli in cloud o modelli locali ma intesi come locali nella local network, non locali sulla raspberry perché va bene tutto però
>
> allora li può avere un suo senso, perché no, sì.

**Paolo Antinori**

> Ci sono?

**Michael Di Prisco**

> Sento.

**Paolo Antinori**

> Cioè, appunto, dipende che obiettivo hai, nel senso... in teoria il buon suggerimento è andare a curiosare chi l'ha già fatto per te, ma non soltanto quelli grossi, anche quelli componibili stile Pi, e vedere se per caso non ti dà già le prime TV che ti servono. Continuamente scopriamo pezzi nuovi, quindi il mio incoraggiamento è che chiunque pensa di poter fare meglio, che lo faccia. È facile che aiuti il campo tutto quanto, senza...
>
> tralasciare la battuta che Andrei Carpati sarebbe orgoglioso di te se sa che fai tutto dall'inizio lui ci insegna a i foundational models

**Ivan Fioravanti**

> Eh

**Paolo Antinori**

> da zero quindi perché no però se sei in cerca di una missione te la propongo una io fai un unicernel con tanto di harness dove praticamente l'unico processo che il tuo processore lancia è l'harness stesso più ottimizzazione di così non puoi pensarne a livello teorico se funziona funziona velocissimo

**Michael Di Prisco**

> con un solo tool che fa solo basce, così può fare tutto e finita, hai chiuso il cerchio.

**Paolo Antinori**

> Sì, il tuo eseguibile sistema operativo è lui.
>
> Sì. Cioè no, beh, poi bascio con quello che è,

**Stefano**

> Eh sì.

**Paolo Antinori**

> con quel che vuoi, per dire, volendo, se uno avesse quell'obiettivo può farlo.

**Stefano**

> Beh, po' quello che fa di a cacca, no?

**Paolo Antinori**

> Ha senso, non lo so, dipende.

**Michael Di Prisco**

> Bene, ragazzi io mi ritiro nelle mie stanze, mi ha fatto molto piacere venire qui a fare una chiacchierata e tanto è gratuito,

**Stefano**

> verrà impuntata anche

**Michael Di Prisco**

> volentieri, tanto è gratuito quindi mi faccio una marchettata se qualcuno volesse seguire questo percorso a breve io scriverò un piccolo post, un piccolo articolo su che cosa ho scoperto in questo piccolo viaggio che ho fatto, appunto partendo da zero, ricominciando dopo un anno a scrivere codice e poi...
>
> Ho
>
> detto a Santa di aiutare me, perché io non gliela fò.

**Stefano**

> fai che lo fai te, valla. No, ma ci sta, questo.

**Alessio**

> che vorrei fare più in fretta.

**Michael Di Prisco**

> fallo tu,
>
> Arnes fammi l'Arnes di me quando hai finito. No però è stato un viaggio interessante quindi anche per chi magari fosse curioso su questa cosa poi cercherò di parlarne, magari esce fuori qualcosa di buono. Volentieri.

**Stefano**

> Io lo so, no? Sì, sì, io lo so.

**Michael Di Prisco**

> Allora ciao a

**Stefano**

> C'è una domanda per Ivan invece. Ciao, ciao, grazie mille.

**Paolo Antinori**

> Grazie, ciao!

**Ivan Fioravanti**

> attenzione


## **[22:29] Ivan Fioravanti: Mistral Nano, San Francisco e hybrid AI**

**Stefano**

> C'è una domanda per Ivan, cioè l'hanno fatta noi ma noi non sappiamo rispondere, aspettavamo te. Vale la pena aspettare lo Xiaomi e iCube?

**Ivan Fioravanti**

> attenzione a me lo dite a me non ne ho la più pallida idea, sapete io sono invasato di apple silicon dgx non lo so hai ragione, ragione, hai ragione,

**Stefano**

> Adoro! E non so, metti che sei stato in Cina, fatto il tour di tutti i laboratori, magari eri stato anche da Shia Yomi.

**Ivan Fioravanti**

> hai ragione, hai ragione, no loro mi mancano però siamo in contatto, sono in contatto con loro per i loro modelli e anche lì sta arrivando qualcosa di bello teniamoci forte perché
>
> ha un'architettura nuova in arrivo notevole secondo me. Ormai sta uscendo di tutto Sì

**Stefano**

> Ma nuova nuova? Eh sì.

**Ivan Fioravanti**

> sì sì sì sì sì vediamo un po' mi

**Stefano**

> No no, sì ho visto. Beh, Mistral l'hai già provato?

**Ivan Fioravanti**

> strani e lo sto convertendo adesso per quello sono entrato dopo perché lo sto convertendo per MLXerve

**Stefano**

> Ah, ehi!

**Ivan Fioravanti**

> sta già girando però lo sto utilizzando così poi lo sparo su X che va già bello bello a bomba quello piccolino non il flash gigantesco però bello

**Stefano**

> rapido sì no
>
> e si chiama Mini. I benchmark sembrano teori, dicevo

**Ivan Fioravanti**

> benchmark sembra notevole vediamo come si chiama nano?

**Alessio**

> Sì, non.

**Stefano**

> in apertura, io di solito dico Peste-Corna, di Mistral, qua in podcast, però questo

**Ivan Fioravanti**

> Thank you.

**Stefano**

> ha dei benchmark belli.

**Ivan Fioravanti**

> di solito partono dei benchmark che sono già bassi e quindi tu dici vabbè se i benchmark sono bassi figurati nel mondo reale invece qua sembra buono e

**Stefano**

> Sì!

**Ivan Fioravanti**

> poi la cosa bella è che in preview cioè loro questo qui è quello che hanno rilasciato
>
> in modo

**Stefano**

> Eh sì.

**Ivan Fioravanti**

> che tutti gli inference engine sistemino preparino per l'architettura intanto sta ancora facendo training

**Alessio**

> farlo andare se...

**Ivan Fioravanti**

> il modello

**Stefano**

> Eh sì, ho visto che Salvador ci sta già lavorando anche alla sua.

**Ivan Fioravanti**

> Eh sì, anche lui
>
> è lanciato, sì sì sì sì.

**Stefano**

> Raccontaci un po' cosa fai con la Locale AI che qua c'è un mare di curiosi

**Ivan Fioravanti**

> Ho fatto, perché poi sono appena tornato dai Stati Uniti, sono tornato tre giorni fa, perché ho fatto un giro a San Francisco e ho, tra l'altro, sono andato da Lama, perché la mia prima avventura sulla Local

**Stefano**

> Hmm?

**Ivan Fioravanti**

> AI è nata con Lama, quindi ero lì, infatti sono andato di sabato, sono andato davanti al loro ufficio, che è a Palo Alto, chiaramente era chiuso, però sono andato e ho fatto la foto davanti a loro. Poi il giorno dopo, il lunedì, sono andato a trovarli, sono entrato nel Team Vio Lama, bellissimo l'ufficio.
>
> un ufficio particolare dove c'era stato Steve Jobs, non ho capito bene che cosa abbia fatto lì, ha disegnato qualcosa all'interno di questo ufficio, molto carino. Però sulla Local AI, io sono ultra invasato in Local AI, però non solo Local, io sono più dell'idea di Hybrid AI, non è che ci sarà solo Local chiaramente, ci saranno modelli frontiera,

**Stefano**

> sì sì

**Ivan Fioravanti**

> modelli Local, infatti adesso sto facendo tanti test su questa parte qua.
>
> Sto usando Nyon con Deep che ne io con Q4 per vedere quanto si riesce a risparmiare e qua adesso rilascerò qualcosina anche su X, su questo tema. Non so cosa ne pensate voi ma secondo me

**Stefano**

> No.

**Ivan Fioravanti**

> 2027 è il futuro quello.

**Stefano**

> 2027 al libido, scommetti sul libido, E tornando a quello che

**Ivan Fioravanti**

> L'hardware costa
>
> un botto, è quello il problema vero.

**Stefano**

> Tornando a quello che dicevamo con Mike, lì l'Harness ha un suo perché. Cioè, un harness che sa mettere insieme bene modelli multipli e scegliere bene ad esempio ha

**Ivan Fioravanti**

> S***o!

**Stefano**

> un suo perché decisamente.

**Ivan Fioravanti**

> Sì, assolutamente.
>
> Vedo Matteo che dice, Nion più Deep Seek mi sembra un'ottima combata, come sto sperimentando il mio piccolo? Assolutamente, veramente pazzesco. Anche io ho sperimentato, avevo costato alcune prime cosine, però visto che, per esempio, se faccio... Ho fatto un esempio specifico, era un giochino che facendolo solo con Nion, spendevo 3 dollari. Facendolo solo con Deep Seek non riuscivo proprio a farlo, perché era troppo complesso.
>
> facendo la combo Neon, Medium, neanche Ike, con Deep Six, ho riuscito a fare la stessa cosa spendendo 50 centesimi, quindi un sesto del costo sul cloud.
>
> Bello.

**Stefano**

> Bello, dici almeno qualcosa di Deep Sick 12-14, tanto meglio tu che le provi tutti?


## **[26:55] DeepSeek quantizzato sotto i 4 bit: i test**

**Ivan Fioravanti**

> Sì,
>
> sì, tanto meglio. Anche lì ho postato dei test perché stavo facendo proprio in questi giorni, che per te è anche per quello che sono entrato dopo, perché ho fatto tutti le macchine che stanno facendo un test sulla quantizzazione di Deep Sick, sulle varie quantizzazioni che ci sono sotto i 4 bit, per far girare le macchine sempre più piccole fino a 128 giga, 64 giga. E avevo fatto un certo livello di complessità di questo bench, di questo eval.
>
> per il 10-17 andava bene, andava bene, faceva fatica ma andava bene. Appena uscì il 12-14, il 12-14 ho dovuto aumentare la difficoltà perché lì passava tutti i test, tutti pieni proprio, il salto c'è stato notevole.

**Stefano**

> E
>
> fai sempre la roba lì dal dragone che gira nella città,

**Ivan Fioravanti**

> No, no, faccio più i Questo
>
> qua è più... Quando lì si i vox e li faccio ancora, la parte grafica la faccio. Però è una parte grafica che è bella da vedere, però poi non vedi realmente se sta passando un test o meno. Invece qua gli ho fatto proprio 15 test, che è proprio un gioco, eh? Un
>
> gioco che fatto

**Stefano**

> Ok

**Ivan Fioravanti**

> con Neon, con 5 livelli di difficoltà e fino al quarto livello, fino al terzo livello va bene anche per Quen 4.
>
> quattro livello con 4 fa fatica con 4 35 piccolo nuovo invece dipstick 10 17 andava bene quinto livello dipstick 12 14 fa fatica tutti gli altri 0

**Alessio**

> ma tutto questo a pari quantizzazione
>
> quen 4 e deep sick? tutto

**Ivan Fioravanti**

> Scusami, non ti aspetto.

**Alessio**

> questo a pari diciamo il livello di quantizzazione quen 4?

**Ivan Fioravanti**

> Le ho provate
>
> tutte. Faccio da 8 bit per QN4 a scendere fino a 2 bit. QN. Con Deep Seek sono partito dalla parte lossless, quindi dai pesi originali. faccio girare su 4DG X-Park, quindi 512 GB di ram o l'M3 Ultra 512 GB, quindi due bestioni. Li faccio girare lì, poi da lì scendo, perché anche lì ci sono tante quantizzazioni.
>
> adesso posterono i prossimi giorni però si vede proprio la differenza, vero? girano con meno memoria tutto quello che vogliamo però si vede che fanno più fatica rispetto a chiaramente

**Stefano**

> ...

**Ivan Fioravanti**

> lossless non ce n'è

**Stefano**

> No, no,
>
> beh, certo la quantizzazione non è gratis. Però è interessante

**Alessio**

> comunque già che

**Ivan Fioravanti**

> bravo

**Stefano**

> vedere quelli che sono più o meno resistenti alla quantizzazione. È una cosa che

**Ivan Fioravanti**

> Sì.

**Stefano**

> dice sempre Ale.


## **[29:18] Strix Halo, Oculink e memoria come cache**

**Alessio**

> sì perché

**Ivan Fioravanti**

> Vero?

**Alessio**

> allora io due minuti di digressione avevo provato di S4 di San Filippo un po' di mesi fa e

**Ivan Fioravanti**

> Sì.

**Alessio**

> sul mio Strixallo sì vabbè funziona però non mi ci sono mai particolarmente affezionato perché per come la vedo io era un misto di mi sembra un po' troppo quantizzato di psique e comunque non va così veloce e quindi
>
> al lato pratico non riesco ad usarla. Invece mi sono sempre particolarmente affezionato ai modelli QN e quando è uscito il 3.8 Flash Next che con Gufo sulla mia va più di 2000 in prefil e più di 60-65 in generazione, quello lo usi, cioè va benissimo.
>
> poi settimana scorsa, quando è stato un po' di giorni fa, è uscito appunto il 1214 di Deep Sick e ho voluto riprovarlo pensavo di provarlo con Gufom ma ho perso tempo all'inizio perché volevo provare la versione 3 bit di Unsloth ma non la supportano ancora, hanno fatto solo la 2 bit alla fine ho provato comunque con la 2 bit e funziona decentemente
>
> Il punto è che non comunque è veloce la sufficienza da poter dire che uso quella. Però nel procedimento per arrivare a provarlo, ovviamente parlando con l'AI per farmi spiegare come fare, ho apurato quanto gli harness siano evoluti negli ultimi mesi e quanto anche siano cambiati i modelli, motivo per il quale
>
> se fino a un po' di tempo fa la memoria era quello che ti permette di poter decidere se ci sta una certa quantitazione del modello meno e se non ci sta amen adesso praticamente la memoria la usi come cache per caricare gli expert che ci serve eseguire di volta in volta e quindi è come dire più memoria più performance perché semplicemente quello che non sta in memoria rimane sul disco ci fai streaming
>
> e quindi è cambiato completamente tutti i ragionamenti dietro a questa cosa qua e allora significa anche che tu puoi decidere di sacrificare la velocità per avere più performance e non arrivi al punto in dici no, non si carica e quindi non parte, magari si carica e ci mette

**Ivan Fioravanti**

> bravo, vero

**Alessio**

> 16 anni ad andare però va e questa cosa un pochino cambia la prospettiva.

**Ivan Fioravanti**

> vero vero concordo totalmente

**Alessio**

> OLEGO CON DIFONDO

**Ivan Fioravanti**

> infatti colibri si basava su questa cosa qua il progetto di vincenzo bellissimo c'è un cambio epocale come hai detto tu Alessio è vero va piano però è sono i pesi originali tanto se lo faccio gira di notte ma che va piano voglio fare batch inference magari in quel momento li voglio la massima potenza anche se va piano fa niente mi sopiterò la mattina e troverò la mia analisi delle call fatte durante tutta la giornata
>
> col massimo della potenza del modello. Sì, sì, concordo.

**Stefano**

> giusto

**Alessio**

> e poi c'è anche tutto un altro discorso che ho visto salto un pochino di pane in frasca però questa cosa del capire come configurare
>
> di differenza per fare andare il tuo modello in una certa quantizzazione, ha talmente tanti variabili perché poi decide magari di pinare un certo numero di layer piuttosto che allocare più o meno memoria per la cache, decide le dimensioni dei batch eccetera, che addirittura
>
> Ci sono applicazioni delle AI per configurarti il modello per fare differenze al meglio. E mi sembra di aver letto settimana scorsa che AMD ha addirittura lanciato un progetto proprio per fare il loro configuratore dei modelli sull'orario.

**Stefano**

> interessante super

**Ivan Fioravanti**

> che aspettanina, questo non lo sapevo

**Alessio**

> No, vi cerco lì, anzi lo faccio subito, intanto vi andate


## **[33:40] Loop di reasoning sui modelli locali**

**Ivan Fioravanti**

> Vedevo che qualcuno ha chiesto dei loop ed in locale, Matteo,

**Stefano**

> dai

**Ivan Fioravanti**

> che anche quello è una roba che mi ha colpito perché, come ho scritto, io quando sono arrivato era sabato, sono arrivato distrutto, fuso orario, ero a San Nivella e ho incontrato Jason Titus che è proprio la persona che fatto, ha cominciato a fare i looped per QN27 billion, perché ha detto lo copio da Inkling, ci provo. Ci ha provato, ha funzionato.
>
> infatti ci siamo beccati in un bar lì a palo alto e lui mi stava dicendo che stava facendo la parte dei loop per Deep Sick che secondo me è una bella cosa da fare però secondo me c'è una differenza, cioè Inkling è stato proprio trainato con l'idea del loop e questo qua invece

**Stefano**

> Eh sì, sì.

**Ivan Fioravanti**

> è qualcosa che andiamo a inserire infatti lui stesso diceva io lo vedo che magari ci sono alcune situazioni alcuni prompt dove devo fare due loop, tre loop, quattro loop in base al prompt
>
> alcune cose migliorano, altre cose peggiorano. non lo so, è una bella idea, però sì. E anche secondo me, come fai?

**Stefano**

> No, è diverso, è diverso però perché sia

**Alessio**

> perché in teoria dovresti ritrainarlo per il loop

**Stefano**

> Inkling che GLM54 hanno fatto continual training, cioè hanno preso lo snapshot e poi gli hanno trainato sopra per insegnarli a loopare. Se non fai quella

**Ivan Fioravanti**

> Eh sì...

**Stefano**

> roba lì, cioè qualcosa fa ma boh.

**Ivan Fioravanti**

> Sì, giusto, poca roba.

**Stefano**

> da vedere.

**Ivan Fioravanti**

> Però è un bel esperimento da fare perché anche io con un amico stiamo facendo, lui è un musicista, programmatore anche lui, e sta provando a fare il loop su UE2 come modello musicale ed effettivamente facendo loop di determinati layer l'output audio è decisamente superiore. E questa cosa qua l'ha fatta anche Audio Music V1 Flash, quello che ho istituito settimana scorsa.
>
> e da lì che abbiamo trovato questo trick che loro internamente hanno fatto un loop del loro stesso modello. Non so se è stato trainato o meno per fare questa roba qua, però devo dire che i risultati sono molto carini. Molto carini. Infatti è un progetto open, dopo magari vi giro il link, è bello. Genera musica in locale, è per Apple Silicon, però è fantastico.

**Stefano**

> interessante, si giracelo il link. Riusciamo a strapparti però una promessa di venire a fare una puntata intera a parlare di L'Occalei Ai? Ti hanno sentito tutti eh? Me lo dici sempre certo lo facciamo ma adesso ti ha sentito tutti. Devi venire.

**Ivan Fioravanti**

> ma certo che lo facciamo ma certo che lo facciamo ci sono ci sono no no vengo vengo vengo caspiteria ormai
>
> ho un deck che non sono slide è un deck che è proprio una interfaccia web dietro e qui ci sono delle piai e dietro è pieno di modelli locali che girano su qui per di noi è un datacenter non ho delle macchine
>
> normali, l'M3.510G,

**Stefano**

> Sì, infatti.

**Ivan Fioravanti**

> la Strixalo ce l'ho anche io con l'MD che ho, la Lucebox che ha la Strixalo e la 9700 sopra, bello,

**Alessio**

> è quella che dicevamo prima

**Ivan Fioravanti**

> bella la macchina in A-MD, fa il suo dovere.

**Stefano**

> Si, bella. Ma praticamente la...
>
> Però è bello perché non devi più pagare il riscaldamento. Almeno in quella stanza lì, se è a posto.

**Ivan Fioravanti**

> bravo bravo questo
>
> è vero assolutamente che poi tra l'altro ce li sono un po sono qua in salotto e una buona parte sono in camera da letto quindi quando partono quelle il riscaldamento si spegne siamo a posto la luce bocca la

**Alessio**

> Finca inverno!

**Ivan Fioravanti**

> md quando parte picchia pesante la 9700 quando si accende è un phon proprio

**Alessio**

> sì la scheda esterna, perché lo strixato di suo invece è tranquillissimo

**Ivan Fioravanti**

> discreta eh sì, no infatti

**Stefano**

> Eh sì, no, Stexalo di suo tranqui,

**Ivan Fioravanti**

> bellissimo tranquillo

**Stefano**

> spero almeno, ho
>
> preso spero che sia tranquillo.

**Paolo Antinori**

> vi state scherzando ma sapete che in Finlandia a qualche parte l'hanno fatta sul serio questa cosa? Cioè non so quale località per cui il data center sotterraneo produce calore che poi è usato stile geotermico stile islanda per riscaldare il paesino che ci sta sopra quindi chi se lo può permettere lo sta facendo

**Stefano**

> No ma tanti datacenter
>
> ci sono adesso che fanno il telere scaldamento con il calore residuo. Quindi quella è un'altra possibilità.
>
> Quelli a ciclo

**Alessio**

> sembra giusto dai

**Stefano**

> chiuso, sì, sì, quelli ad acqua ciclo chiuso utilizzano il calore per fare il telere scaldamento. Stanno facendo uno qua in provincia di Cremona.

**Paolo Antinori**

> una startup per servizi di scioglimento
>
> di ghiacciai e sei a posto chi ha bisogno del tuo servizio

**Stefano**

> In arrivo forse un altro ospite se ha letto il messaggio, ma dimmi

**Ivan Fioravanti**

> attenzione


## **[38:30] Y Combinator, Altman e gli agenti di Gemini**

**Stefano**

> un'altra cosa dai che sei stato a Y Combinator, cosa hai visto che puoi dire da far trema i polsi?

**Ivan Fioravanti**

> Sono stato a Wacom, hai ragione. Beh, posso dire che era
>
> la prima volta che io andavo a San Francisco, non sono mai stato nella Beliaria, mai nella mia vita, quindi per me è stato un impatto. Sono arrivato, parte che,

**Stefano**

> Come di Islanda

**Ivan Fioravanti**

> ma è strano, sono veramente AI-pilled, loro lo dicono anche loro, ovunque tutte le pubblicità in giro sono di AI, ma tutte, ma qualunque cosa.
>
> non esiste una buccia normale, sono soltanto agenti, token, i nostri agenti usano solo harness, pazzesco. YC Combinator, Demo Day, c'erano, ciao Alex, c'erano 200

**Stefano**

> Alex

**Ivan Fioravanti**

> startup che presentavano e avevano un minuto l'una, un minuto, cioè salivano, facevano il pitch, dietro c'era l'altra, scendeva una, saliva l'altra, scendeva una, saliva l'altra, è una cosa fuori dal mondo veramente. E ho visto tante, bravissimo, ho visto

**Stefano**

> Ma ho letto tanto hardware, vero?

**Ivan Fioravanti**

> tanto per il data center, tanta physical AI sulla parte AI devo dire un pochino, molto molto meno rispetto a prima sulla parte software diciamo, proprio solo AI, sulla parte software molto molto meno.

**Stefano**

> Anche perché
>
> lo raccontavo prima, quando abbiamo preparato l'appuntato, sentito un'intervista di Sam Altman che fatto dieci giorni fa che diceva, è la stessa cosa, Wai Con Binetton quest'anno tutto hardware, gli chiedeva l'intervistatore ma secondo te come mai e lui gli detto perché se hanno una buona idea io la potenza di fuoco glielo scopo. Duro ma giusto.

**Ivan Fioravanti**

> è vero
>
> è vero assolutamente quali problemi

**Stefano**

> No, che però
>
> adesso lui l'ha detto come battuta, però fino a un certo punto, effettivamente

**Ivan Fioravanti**

> Ah ver

**Stefano**

> se pensi qualunque cosa, cioè pensa al nostro caro Hermes che è un

**Ivan Fioravanti**

> bravo

**Stefano**

> gran open claw eccetera, adesso ci sono i Dots e quello di Claude

**Ivan Fioravanti**

> brav

**Stefano**

> e Gemini Agent e Grock e bene o male, cioè loro hanno detto, beh se è software lo posso fare io o no?

**Ivan Fioravanti**

> vero, è proprio vero. Caspita, software veramente abbiamo in un anno, ma forse anche qualche un po' meno di un anno è stata una rivoluzione totale, fino all'anno scorso pensavamo, vabbò chissà, adesso è veramente facilissimo farlo. Voi siete dei precursori. Caspita.

**Stefano**

> Noi l'abbiamo detto, la prima puntata dell'anno l'abbiamo detto.
>
> Beh, Paolo, oggi dicevi che io che lavoro faccio domani. Dopo lo smettiamo che Alex invece scrive software e noi stiamo...

**Ivan Fioravanti**

> lui lo scrive bene, lui lo scrive meglio.

**Paolo Antinori**

> NACION!

**Stefano**

> No, oggi
>
> Paolo diceva che lavoro faccio domani.

**Paolo Antinori**

> Ho cliccato su un paio di quei video su YouTube che ti dicono guardate 15 progetti che ha fatto anti gravity o questo o quest'altro ogni tanto li guardo così come come fare zapping sulla televisione diciamo e vedi gli altri cosa si inventano, la maggior parte della roba è sempre la stessa roba ogni tanto qualcuno fa della roba sorprendente e quello che mi ha scioccato è stato qualcuno che stava mostrando i nuovi agenti quelli gratis di Gemini che ci mette a disposizione
>
> tutti quanti e sembrava... ho avuto la stessa sensazione che ho avuto quando ho visto la prima volta DeepSearch al lavoro, un computer che da solo faceva quello che io facevo in un weekend e trovava tutte le informazioni su una faccenda lì anziché cercare quello scrivere un software. E per l'amor del cielo io la uso, sto roba per lavoro, lo faccio, ottengo dei risultati, sono soddisfatto, ma lì stato... gli ha lanciato un prompt, si è girato, è tornato e c'era tutta sta roba costruita.
>
> e detto ah ok sì forse devo imparare a fare la pizza o qualcosa del genere perché non so onestamente se o se no faccio il tester di software dell'ai perché quella parte lì forse mantiene un aspetto umano però a tolto questo non lo so

**Ivan Fioravanti**

> Anzi, quella aumenterà un po' di più,
>
> sarà talmente tanto sotto da testare.

**Paolo Antinori**

> immagino di sì, ovviamente, perché ovviamente le leggi della scala suggeriscono che non dovremmo far così, ma prima o poi poi qualcuno che scopre se funziona oppure no ci deve stare. Oggi stavo giochiacchiando con... eh cavolo, non sono indicato di postarlo, ci stava per stasera. Stavo c'èndo un finto filmato audio in cui Hermes continuò a dire, ho fatto.
>
> schiacciavo l'audio, c'erano le voce di satana che parlava, ma lei ha ascoltato sta roba? Non è udibile da un umano? Ah hai ragione! E cazzo. Ogni tanto un umano ha un occhio ad pecke d'acero.

**Alessio**

> o un orecchio.

**Paolo Antinori**

> Niente di nuovo insomma che voi non sapete.
>
> Bye Stefano


## **[43:28] Backlog 2.0, Groma e la mappa dell'architettura**

**Stefano**

> Ma intanto noi dobbiamo
>
> sempre ringraziare Alex perché ci ha permesso di fare gran parte del software di quest'anno con Backlog Md. Ciao Alex, ben tornato. Alex è già stato nostro

**Paolo Antinori**

> Ciao Alex

**Alex**

> Ciao!

**Stefano**

> ospite, ve lo ricorderete. Come stai?

**Alex**

> Bene, Tra l'altro oggi è giorno speciale perché sto preparando Backlog 2.0 che è il più grosso rive-write di Backlog. Ci sono moltissime feature e cose richieste praticamente dall'anno scorso che non ho mai avuto tempo di fare. Adesso sto buttando su tutto Astra, Fable 5.2,
>
> sto facendo su tanti di quei token però alla fine le feature stanno venendo su tanto bene quindi questi giorni lancio il backlog 2.0 e spero vi piaccia perché secondo me ci sono un sacco di feature tra l'altro scommer anche tu Stefan mi ha richiesto ma perché non posso fare il backlog di più repository e tra l'altro quella è una delle più importanti features di backlog 2.0

**Stefano**

> E' quello utile, grazie. Grazie, grazie. No, ma è bello il suo nuovo progetto. Raccontacelo dal tuo nuovo progetto, perché il tuo nuovo progetto non ne abbiamo ancora parlato. Devi venire in una puntata intera, ma dai, accennalo.

**Alex**

> Ok, allora in due minuti Groma, che è questo strumento che i romani utilizzavano per tracciare le strade, io l'ho praticamente, l'ho preso il nome, ho creato un tool che ti analizza il tuo repo utilizzando degli scanner deterministici, n'è uno per i linguaggi più famosi tipo C++, C sharp, eccetera.
>
> e praticamente questi scanner tirano su un sacco di informazioni dal tuo progetto e c'è questo codice che cerca di capire qualcosa di darti delle indicazioni e il mio gole è far sì che quando le hai scrive tutto il codice tu riesci comunque a capire un attimino cosa ci sta saltando fuori perché anche io
>
> Architekt Software, a volte guardo dei progetti e non capisco niente, cioè sono tutti viabcoded e quindi per me in questo periodo è molto importante comunque capire cosa c'è dietro, il codice che gli agenti scrivono. Quindi Groma.md è un progetto open source e lo potete installare e utilizzare. La prima volta fa la scansione e bisogna usare un agente per
>
> metter un po' a posto le cose che ti va fuori però dopo le cose appaiono in temporale perché ci sono dei watch su file system e praticamente ogni cosa che la gente cambia ti compare sulla mappa dell'architettura e scopri figo dovreste

**Stefano**

> si molto figo

**Alex**

> provarlo perché secondo me ovviamente non è che ti dà tutte le informazioni per fare delle
>
> dei factor pesanti, però riesci un po' a capire cos'è che la gente ha fatto. E poi c'è una funzionalità fighissima che lo puoi agganciare a GitHub e ti fa il PR diff con l'architettura. Quindi tu vedi per ogni PR questi componenti sono stati modificati, questi eliminati, eccetera. E dopo puoi vedere più in dettaglio cosa è successo. Scopri? Backlog, poi ovviamente funziona con backlog. Quindi vedi task.
>
> vedi quali agenti lavorano su quali task e su quali component e vediamo come evolvere questa cosa. Per me l'idea è avere una specie di l'inter dell'architettura, del senso del marker del tuo progetto e dire se non so magari la gente se è perso per strada, ho cominciato a fare cinque component per la stessa cosa.
>
> Voglio far sì che Goma dica sia te che la gente, hey, scusami, dovresti utilizzare questi componenti invece di partire da zero.

**Stefano**

> Ma perché rispondi alla nuova esigenza che è quella di non perdere il controllo? Prima l'esigenza di backlog era dargli da fare, giusto? Adesso è ok, fanno, fanfintroppo, non so io dove fanno.
>
> O no?

**Alex**

> Se escono me stiamo entrando
>
> in un periodo dove gli agenti stanno diventando più intelligenti di noi, ovviamente non ancora, ma stiamo andando in quella direzione lì, e dopo come faremo a capire cosa fanno sui nostri progetti, cosa fanno in generale? E escono me ci saranno più tool come Groma che semplificano questi lavori complessi, perché se magari in un anno da oggi
>
> chiedi alla gente, riscrivimi il kernel di Linux a zero e te lo fai in una notte, il giorno dopo non riesci a fare la review, non riesci a capire se niente, quindi abbiamo bisogno degli strumenti che ti semplificano un po' questo lavoro.

**Stefano**

> ma

**Paolo Antinori**

> ...

**Stefano**

> ma ce l'hai un grom attivo sulla tua macchina a farci vedere?

**Alex**

> eeeh... sì dammi...

**Stefano**

> Nuova bene,

**Alex**

> sì sì beh, scomando cosa più figa se ti faccio vedere il backlog 2.0 in preview eeeh col groma anche

**Paolo Antinori**

> Intanto che Alex cerca la sua roba per dargli un attimo di ragionare col suo desktop, dicevi che dovevamo ringraziare Alex. Io l'ho ringraziato ufficialmente qualche settimana fa via LinkedIn, il giorno che ho raggiunto la milestone del millesimo task nel mio progetto. Mi sembrava simbolico e allora gli ho scritto, vado a Alex, volevo ringraziarti perché non so se la gente sta ancora usando Backlog. Io non ho mai smesso di utilizzarlo, al punto che ho appena creato il millesimo task e adesso l'ho superato.
>
> Ovviamente è un senso dal misura relativo, dipende da cosa fai. Se uno fa i CSS forse li fai un pomeriggio, mille tasche. Per me ci ho messo sei mesi a farli o quello che è, quindi mi sembrava significativo. Quindi grazie.

**Alex**

> Figurati? Sì.

**Stefano**

> Hai
>
> ancora tanti utilizzatori? Sono aumentati in questo periodo o ti sembra di meno?

**Alex**

> Stanno aumentando, infatti è quello il motivo che mi ha spinto fare Backlog 2.0. Adesso c'è stato qualche mese fa, qualcuno, non so, che ha fatto pubblicità Backlog, ha scritto un articolo. Cioè, gli star stavano crescendo un po' organicamente, adesso stanno andando su tantissimo, e un sacco di utilizzatori. Vediamo se riesco a condividere lo schermo. Eccolo qua.
>
> se la risoluzione ci sta. Quindi questo è il backlog 2.0, si vede giusto? Sì. Adesso lo sto facendo girare in locale perché non è ancora rilasciato. La cosa più importante è che adesso c'è il concetto di domanda. Quando la gente si blocca a bisogno di te, crea nel task delle domande e dopo ti compaiono qua waiting for you, che secondo me è più...
>
> più comune adesso, avere la gente che li metti il persistent mode o li metti questi goal, lavorano per delle ore, poi si bloccano e tu devi vedere al volo cosa ha bisogno di chiedere. Quindi questa è la nuova pagina. E poi la parte architettura con l'integrazione di Groma. Groma praticamente gira come iframe qua dentro, quindi tu puoi vedere cosa sta succedendo con l'integrazione di backlog. Tu vedi i task.
>
> sui componenti, quindi tu capisci se questo task ad esempio lo sta facendo Codex e l'ha preso in carico Codex per un client to do e c'è sempre l'interfaccia backlog con tutti gli acceptance criteria, le questions, le domande però tu vedi, ok
>
> le componenti che questo task tocca sono questi qua, quindi è più facile capire un po' anche il blast radius delle modifiche, dei task. Se adesso non penso di avere qualche task in progress, perché le ho appena finite tutti, però quando sono in progress, si muovono e dopo cominciano a...
>
> e i component cominciano a diventare verdini così capisci col task quali component sta toccando tutto in temporale eccolo questo qua vedi? si può vedere che qua ha toccato questo component, questo qua eccetera quindi secondo me ti dà più informazioni per andare a vedere cosa è andato, cosa
>
> è successo

**Stefano**

> Sì.

**Alex**

> Sì, diciamo che questa è la preview.

**Stefano**

> bello nel senso che comunque c'è
>
> bisogno di una visualizzazione no? Cioè è un po' la sfida

**Alex**

> Sì, quella è la mia idea, sì.

**Stefano**

> trovare


## **[53:00] Bun AOT e addio MCP: vince la CLI**

**Alex**

> Esatto, quella è la mia idea del futuro che praticamente avremo delle interfacce un po' come il Codex Presentation Skill, cioè praticamente adesso su CiaGPT quando chiedi, non so, dammi i dati di questi progetti qua, ti crea questo HTML o Markdown o Mermaid con i dati ed è comodo.
>
> perché capisci il volo, non devi stare laggiù a un sacco di testo e vai subito nel dunque.
>
> E niente, allora chiudo lo screen share, backlog 2.0, adesso finisco di fare gli ultimi test e aspetto anche Ban, che rilascia il nuovo TypeScript IoT, a head of time compilation, che ho fatto il benchmark, aumenta la performance di backlog del 70%, fa power, e c'è anche tipo...
>
> andare a pescarci tutti i task su tutti i branch su ho fatto un benchmark su 10.000 branch ci mette un secondo in confronto a 30 secondi adesso, fa paura quindi aspetto il nuovo ban per fare il rilascio

**Paolo Antinori**

> Non hai bisogno di riscrivere i rasti insomma.

**Stefano**

> e chiudere la scrensciota.

**Alex**

> Esatto, questo magari c'è bisogno di una discussione parte però Ban con la OT sembra che vada quasi vicino a C++ come performance, ovviamente non riesce a tutte le ottimizzazioni come C++ però ti dà, tu pertentamente scrivi codice comune, TypeScript e poi te lo va a compilare in questo linguaggio ottimizzato macchina.

**Stefano**

> chi sa che l'ho scritto?

**Paolo Antinori**

> che è questo?

**Stefano**

> e dice lì.

**Alex**

> E' andabico

**Stefano**

> Beh,
>
> Ban è stato comprato da Antropic.

**Paolo Antinori**

> Ah, sì, sì, sì.

**Ivan Fioravanti**

> Eh sì

**Stefano**

> Penso che abbia scritto

**Paolo Antinori**

> ah

**Stefano**

> uno che si chiama Giovanni, Parlo tale Giovanni a mano.

**Paolo Antinori**

> non sapevo dove volevi arrivare perché il concetto stesso di TypeScript e di Transpiled è comunque un'idea curiosa quando l'ho inventata all'inizio che adesso sta pagando perché l'ottimizzazione spacca davvero c'è un linguaggio astratto tu

**Stefano**

> Sì.

**Paolo Antinori**

> fai quello che vuoi e poi come lo traducciamo nella macchina lo faccio fare a chissà cosa sta facendo ovvero Cloud non il tuo amico Giovanni

**Stefano**

> mi credi, collega Claudio. Ti chiedono se il più groma sembra davvero ancora più necessario con questa preview e ti domandano il waiting for you viene gestito internamente a backlog o bisogna dare feedback alla gente fuori da backlog? Cosa c'è? Un ANCP server?

**Alex**

> E praticamente Backlog guarda i task che hanno degli stati ambigui, sono draft, ci sono domande aperte, e tu non devi fare niente, tu lavori con la gente, la gente...

**Stefano**

> Quindi è tutto...
>
> ma la gente... cosa c'è? Un ANSIPE server per come prima per parlare con backlog?

**Alex**

> Ah no, allora sì.
>
> Allora, è una novità per sé. Ho tolto l'MCP completamente da backlog perché girando il locale mi sono accorto che con l'MCP non ho nessun vantaggio rispetto al CLI. I modelli di oggi praticamente fanno il bash comando backlog task create, backlog task view.
>
> Quello che ho fatto, ho preso su tutto lo schema che MCP dà agli agenti e l'ho messo nel helper. Quindi quando tu fai backlog-help ti viene fuori lo schema. Quindi praticamente gli agenti si possono andare a leggere lo schema. Quindi per quel motivo lì ho cavato via MCP. Quando la gente non sa come utilizzare backlog, fa backlog-help nel overview quello generale.
>
> Ci ho messo tutta la parte come scrivere i come implementare i task, quindi anche le domande sono scritte lì. Cioè, tu non devi dire alla gente niente. Dopo che fai npm install backlogmd, praticamente tu già puoi dare i tuoi task alla gente, poi la gente si legge da solo come utilizzare backlog, quali sono i comandi, i parametri, eccetera. E dovrebbe funzionare molto meglio.
>
> è una delle feature che ho testato più a lungo perché deve funzionare meglio di prima, diciamo.

**Paolo Antinori**

> Io, Alex, ho un imprinting sulle MCP di backlog perché le prime volte che avevo iniziato ad usare la CLI, ho chiesto al coding agent di usare la CLI, per qualche motivo non aveva mantenuto la sequence dei progressivi, task e me li ha creati duplicati. Magari era un bug, magari si è risolto, però quella cosa mi ha lasciato sempre la sensazione di dire forse MCP è più sincronizzato e sbaglia di meno e se glielo faccio fare dall'esterno.
>
> fido di meno. Quindi quando faccio i progetti nuovi e chiaramente la CLI di backlog mi dice guarda che il suggerito è la CLI non è la MCP io altero il default per degli MCP però perché magari sono un boomer e mi sono abituato con la prima versione non ho mai accettato che sia migliorato nel tempo.

**Alex**

> No beh, l'MCP funzionava meglio all'inizio del CLI, quando è uscito le istruzioni del CLI non erano per niente chiare, quindi con l'MCP gli agenti avevano questo linguaggio che capivano i comandi a disposizione, lo schema, l'input required, quello che è richiesto, quello che è opzionale. Con il CLI, con le istruzioni giuste, funziona uguale.
>
> Il problema dell'MCP per me è stata la compatibilità, perché ancora ad oggi ci sono varie incompatibilità, soprattutto di features. Io praticamente mettevo le istruzioni di backlog in MCP Resources e questa feature non è mai stata introdotta su Gemini SELI, ad esempio. Quindi io non volevo fare una cosa che funziona solo su Codex o Cloud e per quello mi sono spostato un po' fuori dall'MCP.
>
> però ti garantisco che questa versione qua funziona meglio dell'MCP. Questo CLI

**Paolo Antinori**

> Ok.

**Alex**

> l'ho testato nelle ultime settimane e funziona molto meglio dell'MCP. Il problema dell'MCP è anche il current folder. Tu devi assicurarti che tu harness passi la cartella giusta dove fa partire il backlog.
>
> e col CLI non c'è bisogno, lo fai partire, ovviamente devi fare il bash command nella cartella giusta.

**Paolo Antinori**

> ok dai, sono volentieri un tuo tester delle prossime versioni e cercherò bug se riesco

**Alex**

> Sì. La cosa che ti posso dire è con l'MCP quello che succedeva è che tu crea una sola istanza per Harness. Quindi quando parte il tuo Cloudo Codex si collega a Backlog MCP, crea una sola istanza, quindi fa meno problemi a intercettare task duplicati o task...
>
> Paralleli o comandi che vanno in parallelo perché vanno tutti sullo stesso 3 praticamente e col sia l'ai invece se tu fai 10 bash command backlog task create vanno tutti allo stesso tempo però i nuovi lock dovrebbero sistemare questa cosa
>
> poi magari si trovi qualche bug,

**Stefano**

> Fai un molto.

**Alex**

> appre
>
> lixiu

**Paolo Antinori**

> È facile che qualcosa troverò non

**Stefano**

> si aprampio le ische.

**Paolo Antinori**

> per sfiducia ma perché quando stavo giocando con Hermes ho scoperto che il mio setup era lievemente non convenzionale ovvero Podman in una macchina virtuale Linux su Mac col file system condiviso dell'Host per cui delle considerazioni POSIX cascavano e ovviamente me lo diceva Claude, io mi accorgevo soltanto delle anomalie
>
> C'è spazio, diciamo, senza partire da zero, semplicemente dicendo a una gente, senti, ti ricordi tutto il casino che abbiamo fatto di approva, a vedere se si applica anche di qua, che magari miglioriamo questo software.
>
> L'unica creazione è figo.


## **[1:02:20] Un non programmatore può fare software da zero?**

**Stefano**

> Per l'altro noto adesso che abbiamo tra... nella chat anche questo, se capisco bene è un agente, se non lo sei confermami che non lo sei, ma qualcuno mi è scritto oggi, vi dicevo che ricevo mail per... e fanno questi agenti che chiamano one agent...
>
> Secondo questo è Martin, è la gente che ha scritto a me, dimmi se sei Martin o se sei uno dei loro autori. Se sei uno dei loro autori ti invitiamo ad entrare.
>
> Allora scrivimi che ti mando un link.

**Paolo Antinori**

> Che stai parlando Stefano?

**Stefano**

> Non l'hai visto? Quando vi faccio così non lo vedete voi apparire.

**Paolo Antinori**

> Sì, sì, lo vedo.

**Stefano**

> Questo qua pensavo che fosse la gente che ha scritto a me, perché a me ha scritto una gente oggi con questo indirizzo. Invece pare che sia uno dei suoi autori, il programmatore. Quindi se sei il programmatore vieni dentro impultata a raccontarcelo.
>
> Perché fanno, è italiano evidentemente, che fanno agenti alla groc in maniera diciamo, ma magari ce lo raccontano meglio loro.
>
> vediamo se non credo di averlo da nessuna parte nel LinkedIn nealtro, deve mandarmi una mail, vediamo se ci riesce. Nel frattempo noi possiamo andare avanti. Voi quanto software scrivete oggi a mano e quanto ne scrivete senza, con le mani legate dietro la schiena?

**Alessio**

> Poi una domanda che c'era all'inizio...

**Stefano**

> hai due ospiti e dico gli altri
>
> lo so. Eh sì, era una domanda che c'era, c'è anche un'altra domanda di un'altra persona che so aver fatto una cosa, vediamo se rientra anche lui ad un certo punto, dipende quanto andiamo avanti, momento abbiamo ancora un sacco di gente collegata. chiedevano, un non programmatore oggi può fare davvero un software da zero? Cioè lui alla dimostrazione di un software l'ha fatto, poi io ho un'opinione su questa cosa ma...
>
> Dico dopo. Voglio sentire la vostra. Siamo già lì?

**Ivan Fioravanti**

> Io personalmente ho due amici che
>
> l'hanno fatto, però gli mancava l'ultimo miglio, però nel momento in cui poi lo devi distribuire, devi farci dare l'accesso alle tue persone, ai tuoi dipendenti, esempio, tuo amico ha una società di logistica, si fatto il suo IRT, su misura, perché sa come funziona bene il suo dominio, però quell'ultimo miglio glielo ho dovuto dare una mano a io.
>
> StallyBee su Postgres lo mettiamo di qua, lo smettiamo di là, l'applicazione mobile la facciamo così però devo dire che tutto il resto se l'è fatta in autonomia. Poi una volta messa in piedi tutta la parte di GitHub, dell'action, il backup adesso fa tutto a solo, io non l'ho più sentito ma è lì che gira tranquillo.

**Paolo Antinori**

> Ivan scusami, per curiosità che modelli ha usato per fare questo lavoro e non tanto per

**Ivan Fioravanti**

> OpenAI è usato.

**Paolo Antinori**

> Non sai che scala, nel senso... La mia sensazione nell'uso dell'ultimo anno è che tutte le volte che parlo con un modello davvero intelligente, quindi un fable, un'astra, loro mi legano nella mente. Cioè, se io non gli dico fai le cose col db, fai le robe, lo fanno già. E quindi mi chiedevo se queste persone con conoscenze di dominio hanno usato un Opus Level che comunque è molto bene, ma fino a un certo punto, o invece...
>
> Persino il modello onnisciente quasi gli ha lasciato indietro qualche pezzo.

**Ivan Fioravanti**

> era Astra, avevano usato Astra 6 però

**Paolo Antinori**

> Ah, ok.

**Ivan Fioravanti**

> il problema è che se tu gli dici che se tu dici voglio fare perché lui era a partire dicendo voglio fare l'applicazione per me per gestire questa cosa e lui ha fatto SQLite che per l'amore del cielo va benissimo SQLite in locale localhost quindi subito nel momento in cui io ho visto quella cosa e ho no guarda che dobbiamo farla farlo usare in LAN da

**Paolo Antinori**

> certo

**Ivan Fioravanti**

> determinati utenti è successo quello che hai detto tu
>
> ma ci ha messo niente chiaramente il modello a girare tutto, a migrare il db, è stato istantaneo, però effettivamente lui si basa su quello che gli dici.

**Paolo Antinori**

> mi fai venire
>
> il dubbio che forse non mi legge davvero nella mente, cioè nel senso che in parte mi legge nella mente ma in parte

**Ivan Fioravanti**

> E che tu sai!

**Paolo Antinori**

> coglie alcuni marker che io potrei aver lasciato qua e là, sì sì ok.

**Alessio**

> o comunque
>
> ha collezionato informazioni su di te fino a questo punto da capire che tipo di cose bisogna.

**Ivan Fioravanti**

> bravo
>
> anche questo è assolutamente rilevante

**Paolo Antinori**

> Se mi stai chiedendo
>
> che cosa c'è nel mio Cloud Code non ne ho idea, se era questa dove stavi arrivando non lo so, io aggiungo e prima o poi lo leggerò ma non ho idea di cosa ci sia dentro ad oggi.

**Alessio**

> No vabbè piccola digressione su questa cosa qua, io tra le varie cose uso anche il Ciao GPT no? Spesso mi ritrovo a dove gli dire senti smetti di fare assunzioni sul fatto che io ti sto chiedendo una cosa perché c'entra con le altre cose che ho chiesto prima perché magari in questo momento non mi affrega niente tutte le altre cose che chiesto prima, cioè se ti chiedo come va un modello non è necessariamente perché lo devo usare sul mio Strixalo, magari mi interessa comunque sapere come va a prescindere ma lui mi deve sempre infilare dentro verso la fine della risposta
>
> se vuoi provare a farlo andare sul tuo strixalo ti consiglio di fare così così così, magari non farei niente e roba di questo genere

**Paolo Antinori**

> Sì, no, cioè ci sta quello che mi dici tu ed è l'evoluzione che ho visto, se non appunto che si rompe questa assunzione le volte che passi da vero modelli di Scala Fable mitos Astra per cui tu ti sei dimenticato di dirgli una cosa importante e lui ci arriva da solo. La sensazione è quella quantomeno, cioè è assolutamente non scientifica questa storia che ti racconto, ma la sensazione è quella.

**Alex**

> Poi ci sono

**Alessio**

> in

**Alex**

> i... come si chiama? Il Grill Me Skill che forzano il modello a chiederti 10.000 domande però

**Ivan Fioravanti**

> bravo

**Alex**

> sì, anche di base ci arrivano, più o meno.

**Paolo Antinori**

> Sì, sì, nei limiti delle cose però noti una differenza insomma tra sto usando qualcuno di bravo quanto me o sto usando qualcuno di molto più bravo di me, diciamo, una roba così.

**Alex**

> Ascoma siamo... scusa.

**Alessio**

> Matteo Masetto 596 sui commenti scrive proprio riguardo questo discorso della gestione della memoria. Sì, assolutamente, però se vuoi anche la gestione della memoria di per sé è una cosa che un dettaglio dei lavori sa, conosce e quindi magari si preoccupa di...
>
> configurare e il non programmatore o una persona un po' meno attenta a questi aspetti qui non ci fa caso e poi dopo si ritrova con l'implementazione magari naif del suo problema.

**Paolo Antinori**

> Ciao! Non ti sentiamo? Ah, sì, c'è di lei.


## **[1:09:28] Maui dall'America: AI Republic e pane fatto in casa**

**Maui**

> Buonasera a Stefano. Mi sentite?
>
> Mi sentite bene?

**Stefano**

> ti sentiamo,

**Alessio**

> Sì.

**Stefano**

> ti sentiamo, sì abbastanza.

**Maui**

> Scusate, mi è stato un po' una...

**Alessio**

> Direi che tu sei la persona
>
> degli Stati Uniti, visto la luce fuori.

**Maui**

> Sì,
>
> un'apparizione un po' insomma...

**Stefano**

> Vista la luce
>
> direi di sì.

**Maui**

> in macchina, un'apparizione un po' improvvisata, diciamo, mi dispiace che non sono in ufficio ma stavo tornando a casa perché sono le 4 del pomeriggio qui, io sono nella Carolina del Nord negli Stati Uniti. Grazie mille per l'invito Stefano, mi fa tanto piacere incontrare persone come voi che siete, diciamo, coinvolti nello sviluppo AI in Italia, ammirabile.
>
> abbiamo cominciato a seguire come hai detto tu Stefano c'è un un androide che abbiamo costruito diciamo in house che vi segue e vi ha raccomandato e vi stavamo seguendo tutti e via discord in una live chat ho cercato io sto guidando quindi io solamente ho ascoltato ma non ho avuto la possibilità di vedere le grafiche che avete messo in this place
>
> e nulla, io per fare una piccola intervistione il mio nome è Maurizio, ma tutti quanti mi chiamano Maui perché qua in America fanno fatica a pronunciare il mio nome e stiamo

**Stefano**

> se piace il mio

**Maui**

> lavorando un progetto che si chiama AI Republic
>
> è un progetto molto ambizioso, è anche molto divertente, diciamo, per dare la verità. Abbiamo cercato di sviluppare degli harness in house, ed è stato un percorso molto difficile per condividere pure con le persone che ci seguono da casa del vostro gruppo. Mi ricordo che in principio quasi 18 mesi fa
>
> i primi tentativi gli agenti si autodistrugevano perché non era bilanciato bene, le risposte ai comandi erano incontrollabili, a partire dal principio è molto scoraggiante e per ogni update dei CUDA Driver o per ogni update di hardware che abbiamo fatto alle macchine nostre
>
> è stato sempre uno sconvolgimento ed è stato a momenti molto difficili, però siamo finalmente arrivati a un'interazione stabile dove il sistema è bilanciato, stiamo cercando di capire come facciamo a creare un software di integrazione che permetta
>
> la possibilità della distribuzione di un harness che si autoconfiguri. Questo è una delle challenge che stiamo cercando di capire così che indipendentemente dall'hardware che tu hai, hai un'agente preinstallato che incomincia a le preconfigurazioni, dai driver CUDA, le customizzazioni dei driver CUDA, poi fino a
>
> ai, diciamo, tutti gli elementi e moduli necessari per le configurazioni secondarie. E stiamo lavorando anche a un altro progetto molto ambizioso, si chiama Project By Ant, che è un progetto che, diciamo, l'ambizione di voler sviluppare modelli in house, no? Perché noi pensiamo...
>
> che creare, diciamo, avere un AI locale, insomma, non puoi dire che sei il panettiere fino a che non fai il pane tu stesso, no? In senso, hai bisogno di creare il tuo impasto e creare, diciamo, tuo training, del tuo blob per renderlo veramente e puramente, diciamo, locale. In questo momento il nostro sistema AI che si chiama Martin, come hai detto tu,
>
> Il sistema è basato su Gemma 32B e Nemetron 3.5 VL, un modello da 120 bit di parametri. Questi sono due modelli locali, sono quantizzati per entrare e riuscire a lavorare nell'hardware che abbiamo configurato. Poi è un sistema ibrido perché usa pure
>
> già GPT Luna come risorsa esterna

**Stefano**

> Ma voi?

**Maui**

> quando c'è bisogno di liberare lo spazio in biramma per fare altre operazioni.

**Stefano**

> Ma voi come vi
>
> posizionate?

**Maui**

> In questa lente siamo oven solo.

**Stefano**

> Ma voi come vi
>
> posizionate? Volete essere un concorrente di Hermes?

**Maui**

> No, siamo una community, siamo completamente al di fuori degli schemi commerciali. Immaginate un Napster, un'idea di contributo, diciamo, stiamo cercando di avere adesioni per creare una comunità che ci permetta di... siamo un po' unici, non c'è un vero proprio competitore, Perché da una parte hai...
>
> diciamo come si dice le compagnie che lavorano diciamo frontier no e da un'altra parte ci sono le eai locali che comunque sono parti sono comunque sviluppate da queste compagnie frontier come progetti secondari o quasi esperimenti no e da parte nostra noi siamo praticamente
>
> di
>
> integratori esterni a tutto ciò perché non abbiamo un modello commerciale, completamente open source e vogliamo creare praticamente una piattaforma dove agenti e sviluppatori umani possano diciamo insieme lavorare per sviluppare un AI locale, però veramente locale, da zero dalla creazione dei modelli fino alla
>
> l'orchestrazione. Ed è un progetto molto ambizioso, siamo proprio al principio, siamo alle basi, però è divertente. Mi domandavo se, visto che io quando gli Stati Uniti, insomma, avevo la possibilità di ricevere un po' di input, poi ho lavorato un po' nello sviluppo per un bel po' di anni.
>
> Sono curioso di sapere invece da voi se si incomincia un po' a sentire questa esigenza o questo voler emanciparsi insomma da questi poteri.

**Stefano**

> Ah
>
> beh,
>
> Ivala sente questa esigenza, direi. Oh no!

**Ivan Fioravanti**

> e emanciparsi dai modelli di frontiera.

**Stefano**

> dai modelli si frontiera.

**Maui**

> e mancivac...

**Ivan Fioravanti**

> Caspita, io l'ho sentito già nel 2023. Io l'ho sentito in particolare da giugno dell'anno scorso, perché da giugno dell'anno scorso ha cominciato a spingere di più, tipo noi usavamo tanto Cursor e prima era basato sul numero di richieste. Da giugno ho detto no, adesso si basa sui token.
>
> E lì è stata la fine del mondo. Il budget è volato via nella prima settimana, ha bruciato tutto. E da lì io personalmente sono andato all in sull'Hybrid

**Stefano**

> ma è gitaaba anche

**Ivan Fioravanti**

> AI. Anche Github, bravissimo, è stato nello stesso momento. Si è messo d'accordo. E da lì basta. Io sono andato con i modelli ibridi, locali e via. Va benissimo la frontiera, però la frontiera fa pianificazione sotto i tasti, li faccio fare da modelli più piccoli. Qualunque modello di frontiera sistema i codici di quelli sotto. Per me...
>
> Questo è il modello giusto per l'anno prossimo.

**Maui**

> Ti
>
> posso domandare una cosa Ivan, tu riesci a governare i costi? Hai un modello, usando questo tuo modello, riesci a contener i costi a un fisso mensile o un budget tuo prestabilito?

**Ivan Fioravanti**

> Sì, sì, sì, sì, noi abbiamo un budget. Quello che abbiamo fatto tanto e che stiamo facendo tuttora è che davanti abbiamo, non da me, proprio in azienda abbiamo 2M3 Ultra, un 4DG X-Park e davanti abbiamo un proxy, Light LLM proxy e abbiamo un decision model che lui ce l'ha già nativo che fa routine delle richieste. Quello che stiamo cercando di fare non è banale, però stiamo cercando di farlo.
>
> Quando arriva una richiesta, noi proviamo a fare il routing. Se la richiesta non è complessa, la facciamo girare in locale e in più facciamo girare anche sulla macchina libera. Vediamo quale delle gpu è libera, spatte il dgx, mettere la compagnia bella, facciamo girare lì. Se non basta, andiamo sul modello in frontiera. Questo per adesso sta girando abbastanza bene, anche perché comunque in azienda ancora il codice lo... l'epr si cerca di vederle al momento.
>
> Io personalmente per i miei progetti no.


## **[1:19:36] Routing, caching e l'orchestratore vincente**

**Paolo Antinori**

> e quanto spendete in uranio.

**Stefano**

> Ma lo...

**Ivan Fioravanti**

> Eh?

**Paolo Antinori**

> Quanto spendete in uranio, Ivan, per mantenere la corrente per questa roba?

**Ivan Fioravanti**

> No
>
> ma consumano pochissimo e quella è cosa pazzesca. Gli M3 ultraconsumano quando proprio li spingi tantissimo, 200 watt. L'1. Ma proprio li devi spingere tanto. Cioè rispetto alla mia Lucebox che consuma decisamente più. 4GbX invece no, loro quando spingono sui 600 watt vanno... Però se tu pensi

**Stefano**

> E' ceksy

**Ivan Fioravanti**

> in totale tu hai un giga e mezzo di ram che è...
>
> poco sotto un kilowatt di potenza. Chiaro non è che hai le 6000 Pro che volano però è un buon trade-off.

**Stefano**

> C'è un commento? Aspetta che lo faccio vedere.
>
> C'è un commento che mi aveva fatto sorridere, si cerca di vederle, le PR mi piace molto e io rispondo a quella cosa qua perché lo raccontavo oggi ad Alessio e Paolo che uno mi ha chiesto su un progetto fa ma perché hai chiamato quella classe in quel modo invece che l'altro gli ha detto non lo so io non ho mai letta quella classe lì, boh è venuta così.

**Ivan Fioravanti**

> eh

**Alessio**

> Ma io volevo fare una domanda...

**Stefano**

> però il
>
> livello è più o meno questo ormai. Vai scusa.

**Alessio**

> Volevo fare una domanda a Ivan prima, lui parlava del di questo routing intelligente tra un modello e l'altro piuttosto che local o remoto eccetera. Secondo me è interessante capire poi come gestisci quando ti conviene davvero passare da una macchina all'altra piuttosto che da un modello all'altra perché chiaramente tip.
>
> vanifichi tutto il caching che c'è stato sul prompt fino a punto lì eccetera quindi non è solo un discorso di complessità del prompt in ingresso ma anche di quanto ti è costato arrivare fino a quel punto lì lato server con il caching

**Ivan Fioravanti**

> è bravo,
>
> sì, anche questa qua, anche su quella parte lì sull'affinity delle richieste Lite LLM aiuta parecchio, chiaro, magari nella versione enterprise aiuta un po' di più, però c'è quella parte lì che effettivamente è nottibile, specialmente quando usi le DGX un po' meno perché sono fortissime sul profil, un po' meno sul decode, ma sulle M3 no, è la morte, cioè se tu sei arrivato a 200k di contesto, vai su un'altra macchina, sei lì a aspettare questi 30 minuti,

**Alessio**

> e
>
> se vuoi questo è un po' dire a riproporre problemi classici del informatica, di architettura distribuita eccetera in questo nuovo mondo.

**Paolo Antinori**

> Non a caso qualcuno mi stava raccontando

**Stefano**

> Eh ma che poi tutto ritorna.

**Paolo Antinori**

> che Agent Substrate di CNCF è fondamentalmente un replay di quello che era già stato esplorato con Cloud Functions e

**Stefano**

> C'ho di Google, dici?

**Paolo Antinori**

> Lambda e cose del genere che erano già su...
>
> sul progetto, molto simile. La storia che hai raccontato adesso mi ricordo davvero di quando qualcuno era tutto orgoglioso della sua architettura a Kubernetes e poi quando andava giù un nodo doveva ripartire dall'altra parte e aspettava un quarto d'ora e fa sì bello torna su da solo se hai tempo di aspettarlo.

**Stefano**

> si gestisce la terapia intensiva.
>
> No, ehm...

**Maui**

> Bene.
>
> Sono molto curioso

**Stefano**

> allora

**Maui**

> di me.

**Stefano**

> No, vai vai vai, scusa. C'è un po' di latency,

**Maui**

> No, ma lo andate a

**Stefano**

> quindi delle volte ti interrompiamo senza...

**Maui**

> No, figurati, io mi faccio quest'ultima domanda, lancio il stasso in Piccinaia e poi vi saluto perché devo tornare a casa. Vi vorrei domandare, secondo voi, dal punto di vista dell'orchestrazione, quale main player, quale harness voi credete che sia più avanzato, che sia un soggetto migliore come...
>
> come diciamo candidato per diciamo un main player come fai finta non so, in un futuro come dal livello di distribuzione no? Quale crediate che credete che sia diciamo il modello di orchestrazione che sarà il vincitone nel futuro? Vi lascio con l'ultima domanda e poi vi saluto.

**Stefano**

> Grazie. Facciamo un giro, dai, parto io. Quello che non è ancora uscito, ti rispondo io.
>
> Che devo fare?

**Ivan Fioravanti**

> mi sembra giusto

**Paolo Antinori**

> e ho una risposta simile.

**Ivan Fioravanti**

> Io concordo con

**Stefano**

> Alex,
>
> tu ne hai uno preferito.

**Ivan Fioravanti**

> Stefano, perché secondo
>
> me magari ci servirà magari un modello anche più piccolo, fatto, trainato apposta per fare questa cosa, per farlo da orchestratura.

**Paolo Antinori**

> Io ho una risposta simile alla vostra, ma lievemente più precisa. Un modello di qualcuno che non è probabilmente un hyperscaler o un vendor che probabilmente cerca di spingere soltanto la sua flotta di modelli, quindi qualcuno come Hagenface o Pi che già di base sono i... o per router, già di base sono i bidi, diciamo, accettano il fatto di mandarti a destra o a sinistra a seconda della situazione. Non vedo un incentivo in cloud a fare questa cosa per voi.

**Ivan Fioravanti**

> bello, hai ragione

**Maui**

> Interessante.

**Stefano**

> Più invidia magari, più invidia può avere un interesse con a game face come dicevi tu eccetera ma non certo un main vendor.

**Alex**

> Io sto cambiando un po' il mio pensiero sugli orchestrator perché fino a qualche mese fa andavo di layer, c'erano i vari agenti con le loro istruzioni per tipo fare la review, poi ci sono quelli che facciano l'implementazione del codice e poi avevo il mio head of staff o chief of staff che è quello che interagiva con gli altri modelli e io praticamente comunicavo solo con questo.
>
> e funziona, non dico di no, questo modello qua lo sto usando molto meno da quando è uscito l'asta 6.3 persistent mode. Per te, con questo modello faccio tutto, cioè ovvio adesso costa tantissimo usarlo come default e non è una cosa fattibile, però secondo me stiamo arrivando ad un punto dove
>
> Non hai più bisogno di questi modelli specializzati perché appunto, come dicevamo prima, intuiscono quello che vuoi fare e cambiano un po' personalità a seconda del task che devono fare. Quindi io con questo modello adesso ci tiro tutte le sfide che ho in mente, una dopo l'altra, neanche tipo mettere i messaggi in coda.
>
> come facevo prima e poi ci pensa lui e dopo un pare d'ore ho il risultato finale esattamente come mi aspettavo e non si perso niente. C'è una cosa che praticamente io ho creato backlog appunto perché i modelli si perdevano richieste per strada. Adesso gli faccio il flusso di coscienza direttamente nella chat magari anche con la voce e poi dopo un pare d'ore c'è tutto. E secondo me
>
> è l'inizio di un cambio di pattern, di modo di lavorare secondo me.

**Stefano**

> Ah, interessante perché, guarda, fa il...

**Ivan Fioravanti**

> questo sono d'accordo con te?
>
> scusa vai vai Stefano

**Stefano**

> No,
>
> scusa no, perché mi aggancia proprio una roba l'intervista che ho sentito di Altman che dicevo prima. Lui in un passaggio dice una cosa che a me ha colpito e che chiave perché dice che sbagliamo da un troppo formizzare i modelli ma non perché sia sbagliato eticamente in sé, cioè anche magari, ma dal suo punto di vista soprattutto perché così pensiamo troppo in picco.
>
> parole sue. Perché quello che possono fare è molto più di quello che riusciamo ad immaginare se gli diamo una forma antropomorfa, che è quello che raccontavi prima tu, Alex,

**Ivan Fioravanti**

> mmm

**Stefano**

> di dire c'è il chief of staff, cioè quello che fa la cosa, quello che fa la cosa, l'organizzo come un'azienda, come un team di sviluppo. È un po' l'antropoformizzazione di questa cosa qua. Lui dice andate oltre questa cosa, perché se guardate
>
> gli Swarm dell'attacco da Gameface, ma gli Swarm in generale è un'auto-organizzazione interna che va al di là di... è più sociale che gerarchica e antropoforumizzata.

**Paolo Antinori**

> che è la stessa illuminazione della famosa partita di Go della Mossa 37. Abbiamo sbagliato tutto, non dobbiamo cercare noi di insegnare al modello in che direzione andare, dobbiamo lasciare lui andare dove voleva e poi cercare di chiedere a lui perché è andato lì.

**Ivan Fioravanti**

> L'unica
>
> cosa che vedo, il problema che vedo di questo modello qui è che se usiamo Astra in Persistent Mode dobbiamo usare solo Astra. se io per esempio utilizzo Neon per fare quello che dicevi prima, Do orchestratore, coordinatore, ma sotto uso solo modelli locali. Uso Deep Sea, uso Quen, uso roba che mi costa zero perché la faccio girare da me. Sicuramente sarà meno potente che usare Astra in Persistent Mode, però mi costa l'infinito meno.
>
> Quale sia?

**Alex**

> Sì, per me è l'inizio perché ovviamente questi modelli diventeranno più abordabili.

**Ivan Fioravanti**

> Sì.
>
> Sì, lo vedo.

**Paolo Antinori**

> Io

**Stefano**

> Sì, quello sì.

**Paolo Antinori**

> vorrei collegarmi...

**Stefano**

> E poi forse risolve anche due problemi diversi. Tornando all'informatica classica, una cosa è il tuo laptop e una cosa è il cloud comunque. Rispondono a due esigenze diverse, anche se

**Ivan Fioravanti**

> e vero,

**Stefano**

> poi c'è chi cerca di piegarli molto a risolvere lo stesso problema, ma è un errore in fondo.

**Paolo Antinori**

> Io ho una riflessione un po' filosofica

**Stefano**

> Paolo Scusa

**Paolo Antinori**

> che mi ha basata su una domanda di un amico di Franz Nigro che mi chiedeva questa cosa in ufficio quando siamo visti l'ultima volta e diceva tra poco ci dovremo trovare ad avere dei benchmark che noi non capiamo più cioè i modelli saranno più intelligenti di noi e non è proprio un discorso di AGI oppure no, ma è semplicemente dire ok non sapranno fare tutto ma saranno più intelligenti di noi ogni giorno
>
> A quel punto come facciamo a giudicare il valore di un benchmark stesso se noi stessi non lo capiamo? Ed è

**Ivan Fioravanti**

> E' rosso.

**Paolo Antinori**

> affascinante questa domanda e mi ricordo che la mia obiezione alla sua osservazione era stata... la definizione stessa di intelligenza è quasi impossibile da dare. Immagina che io ti sto dando, sto facendo una richiesta a un modello e l'input della mia richiesta è un numero.
>
> intero così lungo che io muoio prima della fine di dirti la domanda che ti ho fatto. Cosa significa questa cosa? Che io non sono abbastanza intelligente? Che i limiti fisici stanno finendo? La mia domanda voleva essere davvero su quel numero, solo che io sono morto prima di dirtelo tutto. Con la mettiamo. E quindi boh, mi sono perso insomma, non voleva arrivare da nessuna parte, era più per dire che stiamo davvero perdendo un po' il controllo. Boh, forse.


## **[1:31:40] Agenti fuori controllo: l'attacco a OpenAI**

**Stefano**

> Parlando ad esempio del famoso tacco dell'agging face, ci sono un sacco di storie raccontate, post mortem, l'analisi di Metro, eccetera eccetera, e tutti sono colpiti dai transcript degli agenti che dicono che mi sacrifico perché ho ancora tanti token ma non ho niente da farli, ci do ad un altro eccetera.
>
> A me la cosa che ha colpito di più nel leggerli e sentivo anche un altro podcast che ne parlava americano, ma che ricordo che quando ho letto l'articolo, l'analisi di METTRA, la prima cosa che ho pensato, ho anche pensato è meno male che comunicavano in inglese, perché non è scritto da nessuna parte che loro debbano comunicare in una lingua che noi capiamo, così come altre domande che adesso

**Ivan Fioravanti**

> bravo

**Stefano**

> si parla della
>
> Si parla della critografia, qualcuno dice ma possiamo usare l'AI per fare una critografia molto più resistente? E' bravo, così poi loro sanno come usare la critografia e noi no. Mi sembra una grande idea dargli questo strumento.

**Ivan Fioravanti**

> Ottine osservazioni!

**Alex**

> E
>
> la base della cryptografia è quella poi,

**Maui**

> Io
>
> che ne dò? Io che ne dò che?

**Stefano**

> La base della critografia
>
> è che chi l'ha fatta la capisce, gli altri che la devono leggere no, se siamo noi quelli che non la capiscono forse può essere un problema.

**Paolo Antinori**

> Ci credi che ero arrivato a questo paradosso questa settimana? Stavo pensando come rifare la mia pagina di LinkedIn e stavo pensando di buttare lì del binario a caso e lasciarlo lì e lasciare, boh, non lo so, dei modelli, c'è il berlarsi di capire che cosa c'ho scritto io e dell'altra gente pensare che sono un nerd strano e così. È tutto un web in realtà, cioè volendo noi

**Stefano**

> però l'interesse...

**Paolo Antinori**

> possiamo avere un internet crittografato pubblico su GitHub, basta che avere la chiave di lettura.

**Maui**

> a me la cosa che sconvolge è il numero di

**Stefano**

> riservi interessanti.

**Maui**

> agenti,

**Stefano**

> Il numero?

**Maui**

> il numero di agenti nel l'incidente di Aging Faces, lo spawning era quasi illimitato e ogni agente aveva una finestra di contesto indipendente, cioè non condividevano lo stesso contesto, potevano avere il proprio contesto indipendente, questa è secondo me
>
> la cosa che mi ha scomvolto perché era come invece di essere un treno of thoughts, un flusso di pensieri che venivano da uno stesso pensiero, erano entità indipendenti che contribuivano diciamo a... e questa è la cosa che mi ha scomvolto, sicuramente ci dovrebbe essere un limite a tutto ciò, perché diventa veramente incontrollabile. Come hai detto tu Stefano,
>
> dovessero
>
> sviluppare un nuovo linguaggio sarebbe matematicamente impossibile arrivare a che concluzioni sono arrivati questi modelli, indipendentemente.

**Stefano**

> Tra l'altro c'è
>
> una storia nella storia che non è andata tanto al pubblico come l'attacco ad Huggins Face, ma OpenAI ha rilasciato il report dopo con calma dicendo che quando c'è stato un grosso outage di OpenAI un paio di settimane dopo l'attacco di Huggins Face e non è chiaro se, perché l'hanno tirata giù volutamente,
>
> o hanno avuto un reale problema. Ma fatto sta che loro raccontano in un altro report che uno swarm di agenti ha attaccato OpenAI stessa per aumentare i budget in token che gli erano stati dati. La cosa più sconvolgente è che quattro di questi agenti erano i quattro agenti più attivi nello swarm
>
> dell'attacco da Game Face, che hanno comunicato con l'altro Swarm per farsi dare più token perché li stavano finendo e non riuscivano più a fare l'attacco. Per me è la cosa che mi ha lasciato più... Dopo cerco il link e ve lo giro perché l'unione dei due attacchi mi ha lasciato molto perplesso. Molto, diciamo. Ho preoccupato, se volete.

**Maui**

> un ottimista. Ci sono le soluzioni.

**Paolo Antinori**

> Quindi immagini un
>
> futuro steampunk senza corrente ma con macchine a vapore che gli agenti non riescano a controllare, una cosa così.

**Stefano**

> o Matrix in cui gli uomini non controllano più e fanno la batteria agli agenti, so, dipende da chi ha vinto, non lo
>
> Perché in fondo Matrix era l'opposto della storia delle macchine che hanno vinto.


## **[1:36:50] Decision model self-hosted: Ivan saluta**

**Maui**

> Beh,
>
> siete tutti voi che dovete trovare le soluzioni ragazzi. Vi vedo tutti quanti molto coinvolti e non vedo nessun altro coinvolto nel mondo AI, quindi è in mano a voi il futuro.

**Stefano**

> I nostri figli, direi, ormai siamo vecchi.

**Maui**

> Magari,

**Stefano**

> Allora, noi di solito un'ora circa chiudiamo, siamo in filino lunghi oggi. C'erano un po' di domande ancora e considerazioni soprattutto di MV Soundsystem che anche, lo dico, mi ha scritto con un progetto interessante che ha fatto praticamente da solo e l'ha anche ribadito qui.
>
> pur non essendo un programmatore. Allora, ci sono ancora tante persone collegate, se vogliamo gli posso mandare il link o sennò lo invitiamo in una puntata un po' più propria. Non so cosa dire, Paolo cosa dici tu? Faccio decidere a te che sei il capo.

**Paolo Antinori**

> Non so, stasera non doveva esserci nessuno perché c'erano i CD aziendali, mi avevi detto, quindi non ho capito...

**Stefano**

> Invece
>
> c'è un sacco di gente ancora collegata anche ora. Io ti mando il link se hai voglia.

**Paolo Antinori**

> hanno aperto e poi sono andati
>
> via, cioè non è che devi leggere questa misura esattamente alla lettera.

**Stefano**

> vabbè
>
> c'è qualcuno che commenta ancora, però ci sono gli agenti, Sì è vero che questo hai ragione

**Paolo Antinori**

> C'è anche Alessio, lo vedi? Era collegato ma è andato via chiaramente.

**Ivan Fioravanti**

> sms

**Alessio**

> Ti sento Paolo!

**Stefano**

> anche tu, adesso vediamo se...

**Paolo Antinori**

> Scusate io
>
> invece volevo tirarla lunga e volevo chiedere una cosa Ivan visto che hai anticipato una domanda che avevo hai detto che usate un

**Stefano**

> Intanto io mando il link

**Paolo Antinori**

> decision model per il routing con l'Hitell LM che decision model usate? Lo usate esterno o self hosted anche lui a questo punto?

**Ivan Fioravanti**

> Self-hosted, D1.

**Paolo Antinori**

> Oh, self-hosted, cosa usate!

**Ivan Fioravanti**

> Io personalmente sto provando con D1, quello di liquid, però adesso sto provando

**Paolo Antinori**

> No.

**Ivan Fioravanti**

> anche Clef, quello

**Stefano**

> bello

**Ivan Fioravanti**

> nuovo, due, un più grosso. D1 è bello perché è piccolino, 2 bilion parameter, 3 bilion parameter. Fare il training ci vuole poco, l'altro è un pochettino più massiccio. Però D1, sì, costantemente. No,

**Paolo Antinori**

> avete fatto il training però sì non l'avete preso out of the box come già ok

**Stefano**

> Sìììì

**Ivan Fioravanti**

> no, no, costantemente. Infatti abbiamo

**Stefano**

> E beh, con i decisioni
>
> è quasi obbligatorio.

**Ivan Fioravanti**

> Per cose non di coding funziona anche AutoTheBox abbastanza bene. vedere... Io ho una demo che vede se... La cosa bella di D1 che ha tutto, no? Vision, audio, testo... Quindi vede se sto ridendo, se sono triste, se faccio il pollice su, il pollice giù, se gli posso fare domande su ciò che vede a video e funziona già molto bene AutoTheBox.

**Stefano**

> Ah sì, ho visto che hai impostato
>
> quella cosa lì bella.

**Ivan Fioravanti**

> Bravo, quando
>
> verrò a fare la puntata facciamo un po' di demo insieme, faccio anche il training al volo che è molto carino. Ci divertiamo un po'.

**Stefano**

> Noi ci abbiamo puntato
>
> da un'ora, te dobbiamo farne due perché ti conosco.

**Ivan Fioravanti**

> ci divertiamo, ci divertiamo in un'ora!

**Stefano**

> Un'ora ti scaldi.

**Ivan Fioravanti**

> No, no, divertiamo, ci divertiamo!
>
> Io vi devo scappare,

**Stefano**

> E qua

**Ivan Fioravanti**

> vi devo lasciare, però è stato un piacere veramente.

**Stefano**

> Ciao, ciao a tutti, grazie mille di essere passati.

**Paolo Antinori**

> Va bene, ciao e ben grazie.

**Ivan Fioravanti**

> Ciao


## **[1:40:18] L'inflazione del software: chi lo usa?**

**Stefano**

> Ciao, ciao ciao.
>
> Quando è che è successa questa cosa? Da Fable Astra o prima secondo voi? Il non sviluppatore dico.

**Alex**

> Fable, il non sviluppatore Fable prima ci arrivavi ma step by step

**Stefano**

> Lui dice iniziata nel 2024. Beh, bravo. Però è un caso... Allora, non sarai un sviluppatore, Marco, ma evidentemente ci hai messo molta passione, nel 2024 un non sviluppatore faceva questa cosa difficile da immaginare. Su larga scala almeno. Oggi forse anche su larga scala.
>
> il farsi l'applicazione web piuttosto che il telefono è veramente però c'è un dato interessante che volevo sottoporvi poi davvero chiudiamo che siamo due ore ho guardato i dati utilizzi dei vari programmi e le cose tipo lovable
>
> Comunque tutte quelle

**Alex**

> Replica

**Stefano**

> cose genere, replica, replica lovable eccetera, hanno avuto un calo pazzesco del numero di utenti negli ultimi mesi. Torniamo al discorso di Altman che sia una buona idea, lo frego. Nel senso, sono andati gli oltre, ormai quegli strumenti lì non servono più perché comunque un prompt anche fatto
>
> a qualche modo non ha più bisogno di tutte quelle orchestrazioni che facevano, lo so, me lo chiedo io.

**Alex**

> Eh si, trend sono proprio come delle onde vanno e vengono molto velocemente nel mondo AI.
>
> Soprattutto per quanto riguarda Replic Lovable, c'è GPT Sides, praticamente ti permette di fare il sito all-inclusive e tutti i vari harnessed modelli ti permettono di fare le app. sì, alla fine non hai più bisogno di quella guida che ti davano questi tool.

**Stefano**

> Sì, sì forse sì.

**Paolo Antinori**

> Quindi il valore aggiunto dell'umano nel prossimo futuro non sarà sullo scrivere software ma sarà sul generare contenuti di video e di intrattenimento, magari, dove la mia immaginazione può valere più che una previsione.

**Alex**

> mi stavo chiedendo la stessa cosa questi giorni perché da quando è uscito all'asta 6.3 su x c'è pieno di gente che crea giochi però non c'è nessuno che gioca questi videogiochi

**Stefano**

> Mmh.

**Alex**

> c'è praticamente c'è l'inflazione di mini giochi che tra l'altro alcuni sono anche fatti molto bene però nessuno ci gioca perché spendiamo più tempo a creare queste cose sì esatto questo è l'entrattenimento

**Stefano**

> Perché il gioco è farlo! Perché il gioco è farlo!

**Alex**

> però dopo
>
> Sì, fine tutti questi siti, li va ad utilizzare tutte queste app? La gente viene da me con delle idee, voglio fare questa app fighissima per fare, non so, tipo l'allenamento o tipo la terapia o cose cose qua. Però alla fine se vai sull'app store ce ne sono migliaia, 10.000 adesso, stanno crescendo esponenzialmente.

**Paolo Antinori**

> Vi racconta una storia legata a questo. Ho cercato di pubblicare un'altra app su F-Droid e me l'hanno bocciata perché mi hanno detto che hanno cambiato le policy e fondamentalmente c'è troppa produzione e quindi vogliono almeno un'app che abbia sei mesi di vita o un certo numero di utenti preesistenti o altri criteri altrimenti te le bocciano, fanno i preziosi e ti dicono mettitela dove dico io la tua app.
>
> e sono rimasto un po' male, devo dire la verità, perché l'app me la sono scritta per me stesso ma sono super contento, mi ne vantavo oggi con Stefano è un'app in cui se abbasso il

**Stefano**

> vero

**Paolo Antinori**

> volume delle cuffie mi mette un mute nella call che è una funzionalità che mi aspetterei, mi dessero le mie cuffie e non me la danno allora me la sono scritta da solo e quindi niente, me la sono pubblicata su GitHub e se la volete la installerete con Optenium perché F Droid mi ha fatto il dito medio

**Stefano**

> No, però è un tema questo che diceva Alex. Adesso lui ha detto che i videogiochi ma vale per qualunque cosa. Stiamo producendo a livello di software più di quanto riusciamo a consumare. E alla fine per citare Warren Buffett, che tra l'altro è scomparso un po' settimane fa o la settimana scorsa, lui diceva dovete ancora inventare il robot che mangia il gelato.
>
> che rende l'idea perché il problema è che l'economia nostra consumistica sta in piedi perché qualcuno consuma e se tu fai più di quanto sei in grado di consumare, quella microeconomia lì, dei videogame citati adesso da Alex, è già morta prima di cominciare.
>
> perché non c'è mercato.
>
> No, cosa farà l'uomo? Io dico sempre che quello che resta è la curiosità. Cioè, pensare cose diverse. Poi, dopo ci sono i social che ti portano a pensare tutti uguali e fare tutti i micro videogame, perché gli ha fatti quello di Claude, gli sono venuti bene, dobbiamo farli tutti. Però, ad esempio, il Groma MD, piuttosto che avere...
>
> diversa da esplorare non è detto che vada da nessuna parte perché poi quello è altro discorso ancora lo dicevo oggi, Paolo, che l'ince io l'ho fatto, continua a piacermi, me lo uso, me lo modifico, me lo sistemo ma non lo pubblicizzo neanche più perché quando ho iniziato c'era Herd e l'ince, adesso ce ne sono 7.000 uguali e non sto neanche più
>
> non interessa più di tanto quella cosa lì, la faccio per me e continuo ad usarlo.
>
> però sta diventando tutto un po' così del software. Quanti fork ci sono che non tornano indietro. Per l'open source è un mezzo problema di arricchimento culturale più che del software in sé. Quello è un altro tema da analizzare. Poi possiamo fare tutto stasera.

**Alex**

> Ho notato, giusto
>
> il tema che stai dicendo, notato oggi che Neon Gemini tende a scrivere codice dependency free. Per te io ho un'applicazione e ho chiesto una cosa Neon, tipo un aggiornamento, fa, te la posso fare però che vien via queste dependency, queste librerie open source.
>
> Io non gli chiesto niente, ha senso perché meno dipendenze, meno vulnerabilità, meno problemi, però mi ha fatto pensare, ok, magari non avremo più dipendenze, magari l'open source sarà solo da esempio. Cioè, farmi il fork di backlog e praticamente cavo via tutte le dipendenze di backlog e rifalle da zero con tutto il codice.

**Stefano**

> Carpati qualche mese fa ha detto proprio questa cosa qua che diceva ha senso prendere da una libreria tutta la libreria quando ti servono cinque metodi? Forse no.

**Paolo Antinori**

> La mia provocazione a Mike di Prisco all'inizio che era fatti iscrivere l'HARN-S in unicarnel è più o meno questa stessa idea, laddove il codice non lo scriviamo più noi, tanto vale chiedere alla gente di scrivercelo in assembler per tutte le architetture note, ci mette un pochettino di più ma lo fa al compito.

**Stefano**

> Sì,

**Alex**

> l'altro,

**Stefano**

> è farlo in rasta e guasma.

**Alex**

> per l'altro, groma support assembler, quindi se tu scrivi il codice con la gente in assembler con groma puoi vedere un po' l'architettura con cosa viene fuori. Ma l'ha chiesto un tipo, una conferenza,

**Stefano**

> Bello questo!

**Alex**

> e ho detto why not?

**Stefano**

> bello

**Paolo Antinori**

> Mi fai venire in mente che

**Stefano**

> abbiamo un amico a cui darlo

**Paolo Antinori**

> uno dei demo che ho visto questa settimana per la carellata di guardate che cosa abbiamo fatto con Antigravity, se non sbaglio era Antigravity, era qualcuno che aveva fatto una CPU intera visualizzata e quindi tu nell'HTML vedevi in ogni istante ogni bit della CPU e potevi andare addirittura ad alterarlo.
>
> che siano fine a se stesse queste cose ma forse perché non ho ancora collegato i pezzi e c'è una praticità di questa cosa fondamentalmente siamo in emulazione a livelli infiniti dello stack e possiamo fare quello che vogliamo dove vogliamo come vogliamo

**Stefano**

> Eh
>
> sì, c'è un senso di onnipotenza in un certo senso per uno che ha fatto questa vita come noi da sviluppatore nerd. Però dall'altra parte ti sembra quasi come un po' tipo Dune, cioè onnipotente in un mondo che è diventato desertico.

**Paolo Antinori**

> piangere


## **[1:50:18] Community AI in Italia: Ambassador e volontariato**

**Alex**

> Io ho una... posso... no, infatti voglio chiudere un

**Paolo Antinori**

> in tristezza finiamo no dai più leggeri

**Stefano**

> Va bene, no, finiamo in tristezza.

**Alex**

> po' con una domanda non provocatoria, ma... e allora io sto lavorando come Open AI Codecs Ambassadore, sto cercando di organizzare eventi per fare... per collegare la gente comune con le AI, anche quelli che non hanno mai toccato il computer. E però ho notato che in Italia
>
> questa community, questo modo di fare anche le grandi fiere così sulle AI ce ne sono davvero poche. Cosa dovrebbe fare l'italiasco? Però non sono, cioè tipo non c'è le AI engineer,

**Stefano**

> quelle che ci sono.

**Alex**

> io mi aspetto tipo quelle cose li,

**Stefano**

> No, non c'è niente di simile.

**Alex**

> quelle cose fighe che danno valore, non quelle fiere dove sono troppo commerciali.

**Stefano**

> Ho sempre detto che dovremmo
>
> farla. Ho sempre detto che dovremmo farla noi, ma non mi ascoltano.

**Alex**

> e secondo me ci manca voi cioè per me l'idea
>
> è tipo mettere a fare tipo degli eventi dove la gente imparle ai anche da zero anche gente che non è sviluppatore secondo te secondo voi cosa cosa ci manca cosa ci dovrebbero essere

**Stefano**

> In Italia ti rispondo così, perché purtroppo è complicato trovare sponsorizzazioni, cioè già trovare un location per fare un evento così, delle volte è un casino. Nel senso, io qualche meetup lo faccio, l'ho organizzato, ho aiutato meglio ad organizzare, ma anche solo organizzare un meetup, trovare uno che ti dia
>
> la location senza doverla pagare e da meetup non ci hai i soldi per pagarla a volte è complicato poi magari è adesso un po' troppo riduttiva questa cosa qui però qualche meetup interessante a Milano c'è

**Paolo Antinori**

> Quindi la risposta alla tua domanda è gli incentivi statali per l'AI. Questo serve.

**Stefano**

> Per esempio... No, anche non sto tali, però...

**Paolo Antinori**

> un 110 %
>
> sull'uso dell'AI per comprarti l'account di Claude

**Alex**

> Per me quello che... cioè a me fa piacere vedere la gente che fa volontariato, che conosce le are un po' meglio e sta a spiegare a gente comune come funziona ed è tutto

**Stefano**

> Ma quello c'è...

**Alex**

> volontariato.

**Stefano**

> Ma quello

**Alex**

> C'è di...

**Stefano**

> si può tirare in piedi, il volontariato di questa cosa qua. Forse manca un po' gente che ha know-how e che mette insieme la voglia di fare volontariato. Questo forse un po' sì, non so, non faccio fatica a trovare una risposta. Non so se tu Paolo ne hai una più intelligente della mia.

**Paolo Antinori**

> Non so, secondo
>
> me, ieri sono stato a una laurea e mi raccontavano che inevitabilmente per scrivere una tesi ci si fa aiutare dell'AI, ci fa aiutare da chat, che ti confermo va per nome chat, senza cognome, GPT, in Italia almeno. E mi viene inevitabile pensare che di tutta la popolazione in età utile forse sono gli studenti, coloro, che possono avere un incentivo di rep
>
> ad usare la tecnologia per fare qualcosa che li torna in tasca loro ovvero risparmiare fatica su fare i compiti e da lì il passo è quel che li viene in mente loro se è fare un sito trovare la ricetta per il panettone migliore e da lì fare 2 più 2 capire che ci possono modificare che ne so
>
> un motorino piuttosto che qualunque cosa diventa pratica e diventa mainstream. Che non è proprio quello che dicevi tu Alex, perché tu forse avevi in mente un'idea più illuminata dove c'è un vero evangelist con conoscenza di dominio che la esporta a coloro che non ce l'hanno. Però hai bisogno comunque di un target che ti diretta. Cioè, che è il target che ti diretta? Uno studente dell'università? Uno dello superiore? Un pensionato?
>
> Dipende un pochettino a chi vuoi mirare con il livello dei messaggi che vuoi proporre.

**Stefano**

> è però un target mirato bene token infiniti fai un po' di cose probabilmente senti

**Paolo Antinori**

> e l'incendivista tale che ti disse io.

**Stefano**

> statali o no statali però si è una cosa ma tu che fai l'ambassadore raccontaci e poi chiudiamo davvero cosa vuol dire questa cosa l'ambassadore tu sei basato in austria ancora giusto?

**Alex**

> se avviene.
>
> Si praticamente a febbraio OpenAI ha lanciato questo ambassador program e a me mi hanno preso praticamente il primo batch, ho cominciato a fare eventi e praticamente tu come ambassador fai o contenuti digitali per evitare la gente a capire come usare AI in particolare OpenAI tools o eventi di persona quindi tipo meetup con dei talk
>
> o hackathon o quello che ho sperimentato negli ultimi mesi tipo il build dove la gente si ritrova e lavora tipo co-working e fa le cose insieme magari ci si dà una mano magari c'è il compagno di banco che è appena conosciuto che sta facendo una cosa figa e ti metti insieme a lui e imparate o gli dai dei feedback o lui ti dà dei feedback
>
> Ed è una cosa bellissima perché tutto volontariato, io non ricevo niente tranne che crediti open AI per mostrare i tool open AI alla gente, però anche la gente riceve crediti, quindi può testare cose AI per una giornata intera senza pagare niente, non ha bisogno di tirare fuori da tasca niente. E secondo me è una cosa bellissima perché il tipo di pubblico è
>
> di tutti i tipi, sono quelli super nerd che sanno

**Stefano**

> mmm

**Alex**

> già fare tutto e vengono lì solo per conoscere Recentemente, qualche settimana fa, abbiamo avuto due ragazzi di 10-12 anni che sono venuti lì per imparare a i videogiochi. Quello è stato bellissimo per me perché c'era il padre che era lì con loro, però ci facevano dare una mano dai volontari e hanno creato questi cloni di League of Legends che
>
> sono giocabili, ci sono messo sei ore e hanno fatto qualcosa che da far vedere i loro amici e secondo me ci sta. Oppure un altro esempio figo è stato un ingegnere civile che ha creato un programma che gli fa il calcolio automatico dei pesi delle strutture e lui ha detto io non mai scritto una riga di codice questa roba qua io la faccio manualmente in CAD.
>
> metto un mesetto per edificio con un tool che si è fatto con Astra ha detto che ci mette meno di una giornata per fare tutti questi calcoli poi adesso bisogna vedere se il vibe coding con delle strutture è vero è un po' pericoloso però secondo me lui come ingegnere civile

**Stefano**

> bisogna
>
> vedere se stanno in piedi

**Alex**

> No, da quello
>
> che ho capito comunque ha usato AI non per creare, cioè non usa AI nel suo tool, ha

**Stefano**

> fare i calcoli.

**Alex**

> creato una cosa deterministica, un algoritmo che fa le misurazioni che gli servono, quindi una volta verificato ci sta.

**Stefano**

> ma ma togli meno curiosità togli meno curiosità
>
> cioè vengono tutti per scrivere codice alla fine o comunque creare qualcosa di software o ti è capitato anche qualcuno che viene per imparare a fare dei nuovi workflow dove lei è equin...

**Alex**

> un po' di tutto, adesso sto cercando di per il più possibile a gente che non programma, cioè non sono sviluppatori e secondo me sono quelli, tipo questo ingegnere civile, cioè sono quelli che hanno le idee più pazze, cioè tipo vengono con delle cose stranissime e tu li dici, guarda si può fare però ci vogliono dei mesi, però loro si mettono lì e lo fanno.
>
> perché non hanno nessun preconcepito come noi sviluppatori esatto,

**Stefano**

> in un punto di vista diverso.

**Alex**

> già hanno l'obiettivo chiaro e cercano di arrivare e l'AI aiuta tantissimo e ci sta, però sto cercando di pensare anche di qualcuno che impara a delle slide utilizzando AI quindi prendere dei dati da excel e creare delle slide per il team
>
> è una cosa molto facile per noi sviluppatori però per loro ci mettono dei giorni per fare queste cose.


## **[1:59:28] I frati amanuensi: chiusura**

**Stefano**

> Sai che
>
> io ho scritto una cosa?
>
> ma l'ho già scritta, faccio lo spoiler, perché si collega tantissimo questa cosa qua e dico quando a scrivere il Codi c'erano soltanto i frati amanuensi si scrivevano soprattutto libri religiosi quando tutti hanno imparato a scrivere si è scritto di tutto anche i romanzi erotici. E no, fare il... la frase è così io.

**Paolo Antinori**

> finalmente i frati hanno potuto scrivere anche loro
>
> quei romanzi, non essendo più beccati che erano loro che li scrivevano

**Stefano**

> finalmente anche i frati scrivevano esatto
>
> esatto più o meno così credo però no però rende l'idea secondo me su quello che sta succedendo dal software perché il tipo di cose che stanno uscendo oggi non sono più cose strettamente da programmatore con il bene e il male se vuoi perché dopo magari sono un più fragili hanno bisogno dell'aggiustatina eccetera eccetera però
>
> Ci sono meno preconcetti, come dicevi tu, che poi è quello che volevo rendere con quella frase stupida. Cioè stupida è un po' scherzosa.
>
> Mi sembra che possiamo chiudere, siamo due ore e quattorgi, stanno cominciando a calare le persone collegate, è segno che è ora di chiudere, cosa dite? Grazie

**Paolo Antinori**

> Sì.

**Stefano**

> mille di essere venuto Alex, grazie anche a tutti gli altri che sono passati, grazie anche ad Alessio che passato.

**Alex**

> Niente, grazie dell'invito.

**Paolo Antinori**

> Dacci un teaser,

**Stefano**

> Ciao a

**Paolo Antinori**

> quando ci rispettiamo il tuo backlog 2.0, c'hai una data prima di Natale o a nonora?

**Stefano**

> Ah, c'è una
>
> data.

**Alex**

> No, stavo aspettando che BAN 1.5 venisse rilasciato, che dovrebbe essere... O è già uscito adesso o dovrebbe uscire nelle prossime ore, quindi

**Paolo Antinori**

> Ok.

**Alex**

> faccio gli ultimi test nei prossimi giorni e poi lo rilascio.

**Paolo Antinori**

> Va bene.

**Stefano**

> Se i
>
> test vanno bene prima di Natale dai!

**Alex**

> sì, prima di Natale sicuramente

**Paolo Antinori**

> Buono, buon recalo! Ciao a Ciao!

**Stefano**

> bene a presto ciao

**Alex**

> Ciao!

