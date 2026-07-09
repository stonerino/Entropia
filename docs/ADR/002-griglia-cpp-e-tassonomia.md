# ADR-002 — Griglia CPU in C++, tassonomia Campi/Popolazioni/Protagonisti, agenti locali

**Stato:** Accettata
**Data:** _(compila con la data in cui esegui T-M0.1)_
**Milestone:** M0 — Fondazione

---

## Contesto

ENTROPIA simula un mondo che deve reggersi da solo: clima, umidità del suolo, ecologia vegetale, fuoco, declino, fauna. Lo sviluppatore è solo, alle prime armi con Unreal, e ha posto un vincolo esplicito: **costruire il sistema finale mattone per mattone, senza prototipi Blueprint destinati a essere riscritti quando arriva la scala.**

Serviva quindi decidere, prima di scrivere una riga: dove vive lo stato del mondo, con quale linguaggio si aggiorna, e — punto emerso in seguito — con che tipo di regola.

## Decisione

**1. Tassonomia a tre nature.** Ogni cosa simulata appartiene a una di queste, e ognuna ha la sua rappresentazione ottimale:

- **Campi** — stato spaziale continuo (temperatura, umidità, vento, biomassa per specie, influenza). Rappresentazione: array piatti *structure-of-arrays*, double-buffered, su una griglia mondo unica, dentro un `UWorldSubsystem` C++. Non sono entità: sono tessuto.
- **Popolazioni** — molte unità simili (piante, fauna, strutture, domani gli abitanti). Rappresentazione a due livelli: puri dati in array + rendering a istanze; **promozione** ad Actor pieno vicino al giocatore, demozione quando si allontana.
- **Protagonisti** — entità uniche e pesanti (giocatore-sonda, personaggi profondi). Actor + Component classici, StateTree per il comportamento.

**2. La vegetazione è un campo, non una popolazione.** Non si simulano centomila piante: si simula la densità di biomassa per specie per cella. Le piante individuali esistono solo come materializzazione (istanze, o Actor promossi).

**3. Nucleo in C++, guscio in Blueprint.** Un orchestratore unico (`UEntropiaWorldSubsystem`) esegue lo step dei moduli in ordine esplicito e fisso: Clock → Clima → Suolo → Vegetazione → Declino → Eventi. I moduli sono classi C++ semplici che operano su struct; nessuna eredita da `AActor`. Blueprint fa il resto: HUD di debug, presentazione, interazione, grafi PCG.

**Regola di confine, invariante:** il Blueprint *legge* la simulazione e le manda *intenti*. Non contiene mai logica di simulazione.

**4. La regola di aggiornamento è locale e stocastica, non un'equazione globale.** Ogni cella decide il proprio stato futuro guardando sé stessa e i vicini, tirando un dado pesato dalle proprie condizioni — non applicando una formula liscia identica ovunque. Questo è ciò che rende il sistema *agentico* pur vivendo dentro un array: un automa cellulare è esattamente questo. È il prerequisito perché l'accoppiamento vegetazione-fuoco produca il mosaico auto-organizzato dei sistemi reali.

## Alternative considerate

**Tutto in Blueprint.** Scartata su mandato esplicito. Sul merito: un ciclo su ~15.600 celle in Blueprint costa ordini di grandezza in più che in C++, e in time-lapse a 600× quel ciclo gira seicento volte più spesso — la differenza tra fluido e ingiocabile. Costruirlo in Blueprint oggi significa riscriverlo in C++ domani.

**Mass Entity (ECS).** Scartata. I numeri della Bibbia (300–450 abitanti + centinaia di capi di fauna) sono un ordine di grandezza sotto la soglia in cui Mass ripaga il proprio costo (C++ intensivo, API storicamente instabile, debugging opaco). Inoltre la vera pressione di scala non sono gli agenti ma i campi e le istanze, che non passano da un ECS. **Criterio oggettivo di ripensamento:** se una feature futura richiedesse oltre 3.000–5.000 agenti simultaneamente attivi con movimento per-frame, si rivaluta Mass *per quel solo layer*.

**Griglia su GPU (compute shader).** Scartata per ora. Sarebbe più veloce, ma il gameplay deve leggere lo stato da CPU a ogni frame, e il readback introduce latenza e complessità che a questa scala non comprano nulla. Riconsiderabile solo se la risoluzione dei campi dovesse decuplicare.

## Conseguenze

**Positive.** Le fondamenta reggono la scala per costruzione. La separazione simulazione/presentazione rende sostituibile il render path (es. adottare Nanite Foliage in futuro) senza toccare il modello ecologico. La stessa infrastruttura di griglia serve clima, ecologia, fuoco e — in Fase Tribù — i campi d'influenza dei confini fluidi.

**Negative, accettate.** Va imparato il C++, ed è una parete reale per un principiante. Mitigazione: il nucleo è quasi *plain C++* (array, struct, cicli `for`, poche macro `UFUNCTION`/`USTRUCT` per esporlo a Blueprint) — niente gerarchie di Actor, niente replication, niente template. Onboarding dedicato in T-M0.2, Live Coding per iterare, MCP per leggere i valori veri.

**Invarianti da non violare mai.** I visual *campionano* i campi, mai il contrario: la risoluzione della griglia non è mai accoppiata alla fedeltà visiva. La cella è la verità; un Actor promosso è una vista temporanea con write-back.
