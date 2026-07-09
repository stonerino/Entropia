# ADR-004 — La persistenza come pilastro ("il mondo ricorda")

**Stato:** Accettata
**Data:** _(compila con la data in cui esegui T-M0.1)_
**Milestone:** M0 — Fondazione

---

## Contesto

Requisito di design esplicito: **la simulazione gira solo durante il gioco, ma il mondo ricorda da dove si è interrotto.** Non è un dettaglio di comodità: è ciò che rende il mondo un luogo invece che una scena ricaricata.

Nella pratica comune, la persistenza è l'ultima cosa che si costruisce. È anche il debito tecnico che uccide più progetti simulativi: quando venti sistemi esistono già, ognuno con la propria forma dei dati e nessuno progettato per essere serializzato, scrivere il salvataggio diventa un mese di lavoro e una fonte inesauribile di bug.

## Decisione

**1. La persistenza si pianta in M0**, quando lo stato del mondo è composto da due campi e un orologio. Task `T-M0.7`: serializzazione binaria versionata della griglia e del Clock, con funzioni `SalvaMondo`/`CaricaMondo` e un test di round-trip.

**2. Ogni nuovo campo o popolazione entra nello snapshot nel momento in cui nasce.** È una checklist di fase, non un lavoro finale: la clausola «entra nel salvataggio» compare nei criteri di uscita di M1, M2, M3, M4.

**3. Si salva lo stato, non la storia.** Poiché il mondo è non-deterministico (ADR-001), non occorre conservare lo stato dei generatori casuali: nessuno riprodurrà nulla. Il salvataggio è la *fotografia* del mondo adesso; il caricamento riprende a dipingerci sopra con casualità nuova. Il mondo ricorda **dov'era**, non **cosa avrebbe fatto**.

**4. Politica di migrazione durante lo sviluppo.** Per tutta la Fase Mondo e la Fase Tribù, **nessuna garanzia di compatibilità dei salvataggi tra versioni**. Il numero di versione dentro lo snapshot serve a *rifiutare* con un messaggio chiaro un file incompatibile, non a migrarlo. Cancellare un salvataggio vecchio e ricominciare è normale e accettabile in questa fase. Si scrive una vera funzione di migrazione solo a partire dalla prima beta verticale giocabile, quando i salvataggi acquistano valore come esperienza e non solo come dato di debug.

## Alternative considerate

**Persistenza a fine Fase Mondo (M5), come in origine.** Scartata dopo la rimodulazione: la forma dei dati da salvare cresce a ogni milestone; impararla su due campi costa ore, impararla su venti sistemi costa settimane. Il task M5.2 resta, ma come *estensione* di fondamenta già posate, non come invenzione da zero.

**Serializzazione tramite `SaveGame` di Unreal (UPROPERTY-based).** Da valutare in T-M0.7 sul campo; l'orientamento è verso una serializzazione binaria esplicita degli array, perché i campi sono grandi blocchi omogenei di float, e un archivio binario diretto è più compatto e più veloce di una riflessione proprietà per proprietà. La scelta finale sarà annotata qui.

**Migrazione dei salvataggi fin da subito.** Scartata: scrivere codice di migrazione per uno schema che cambierà cinquanta volte è lavoro buttato. Il rifiuto esplicito con messaggio chiaro costa tre righe e previene il panico da "salvataggio rotto".

## Conseguenze

**Positive.** Il debito di persistenza — uno dei rischi classici del genere — è neutralizzato per costruzione. Il finale della Bibbia (§16: il salvataggio che si chiude per sempre) diventa tecnicamente quasi gratuito. La decisione futura sul "mondo offline" (le tribù evolvono a gioco spento?) resta una scelta di design e non un vincolo tecnico: l'architettura è *catch-up-ready* — al caricamento si potrà, se si vorrà, far girare un intervallo simulato per approssimare il tempo trascorso.

**Negative, accettate.** Un po' di lavoro anticipato in M0, e la disciplina di non dimenticare mai la clausola «entra nel salvataggio» quando si aggiunge un campo. Mitigazione: la clausola è scritta nei criteri di uscita di ogni milestone.
