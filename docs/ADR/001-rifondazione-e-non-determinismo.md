# ADR-001 — Rifondazione del progetto e non-determinismo per scelta

**Stato:** Accettata
**Data:** _(compila con la data in cui esegui T-M0.1)_
**Milestone:** M0 — Fondazione

---

## Contesto

Esiste un progetto Unreal precedente, costruito imparando il motore, contenente fra le altre cose una macchina a stati in `BP_Abitante`. Nel frattempo: (a) il motore è passato a UE 5.8, ultima release maggiore pianificata di UE5; (b) l'architettura del progetto è stata ripensata da capo, con una tassonomia esplicita Campi / Popolazioni / Protagonisti; (c) è stato deciso che la simulazione gira solo durante il gioco, ma che il mondo persiste tra le sessioni.

Restava aperta una tensione: preservare il progetto esistente (migrando ciò che funziona) oppure rifondare da zero.

Parallelamente, la prima stesura del piano tecnico poneva il **determinismo** (stesso seme → stessa storia, verificabile con hash) come obiettivo architetturale, per permettere test automatici headless. Questa scelta imponeva vincoli pesanti: casualità rigidamente controllata, divieto di iterare su strutture non ordinate, stato del mondo mai dipendente dalla fisica, nessuna dipendenza dal tempo reale.

## Decisione

**1. Si rifonda.** Nuovo progetto UE 5.8, pulito. Il progetto precedente resta come *cava*: da esso si attinge per asset, materiali e — soprattutto — per le lezioni imparate. Nessun Blueprint di sistema viene migrato. La FSM di `BP_Abitante` si archivia come documentazione di intenti (cosa doveva fare un abitante); il pensiero si travasa, il grafo no.

**2. Il mondo è non-deterministico per scelta.** La casualità è genuina: ogni partita evolve diversamente, e questo è un obiettivo di design, non un difetto. Cadono di conseguenza il contratto seme→hash, la batteria di test headless offline, e le regole di purezza che il determinismo imponeva.

**3. Resta il timestep fisso, per un motivo diverso.** La simulazione avanza a passi costanti indipendenti dal framerate, tramite accumulatore. Questo non è determinismo: è **stabilità**. Un frame lento non deve far "saltare" l'ecologia. Costa nulla ed è buona ingegneria.

*Distinzione da tenere presente per tutto il progetto: timestep fisso ≠ determinismo.*

## Alternative considerate

**Migrare il progetto esistente.** Scartata: salto di versione del motore, reset architetturale già deciso, e gli abitanti (unico contenuto migrabile) andrebbero comunque riscritti in Fase Tribù dentro un'architettura — l'allocatore di capacità — che allora non esisteva. Costo della rifondazione: qualche giorno. Costo del debito ereditato: anni.

**Mantenere il determinismo.** Scartata perché il determinismo non è mai vissuto dal giocatore: era uno strumento di sviluppo (test riproducibili). Il suo costo architetturale è alto e permanente; il beneficio è sostituibile con uno strumento più adatto a un mondo casuale — il time-lapse in gioco (ADR non ancora scritto, vedi §1.3.8b del piano). Inoltre il determinismo vietava alla fisica di influenzare lo stato del mondo, un vincolo che ora possiamo rilassare.

## Conseguenze

**Positive.** Fondamenta senza detriti. Libertà di usare casualità genuina ovunque serva. La fisica può contribuire con eventi discreti alla verità del mondo. La persistenza si semplifica: non occorre salvare lo stato dei generatori casuali, perché non si riproduce nulla — si conserva solo la fotografia dello stato.

**Negative, accettate.** I bug diventano non riproducibili: non si può "rigiocare identico" una sessione che ha prodotto un comportamento strano. Mitigazione: l'`EventLog` strutturato append-only (da M4.3) funge da scatola nera; l'ispezione dei valori vivi via MCP e HUD sostituisce la riesecuzione. La validazione dell'omeostasi diventa un giudizio informato su più osservazioni in time-lapse, non un test automatico che passa o fallisce.

**Neutre.** Il vecchio progetto va conservato in sola lettura, non cancellato: serve come archivio di asset e di memoria.
