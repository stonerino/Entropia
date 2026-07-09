# ADR-003 — La verità del mondo vive nei campi, non nella fisica

**Stato:** Accettata
**Data:** _(compila con la data in cui esegui T-M0.1)_
**Milestone:** M0 — Fondazione

---

## Contesto

Unreal offre Chaos, un sistema di fisica e distruzione potente e visivamente spettacolare. La tentazione, in un gioco su un mondo che si sgretola, è di far *essere* il mondo la sua fisica: alberi che cadono davvero, capanne che crollano davvero, e lo stato del mondo che è la somma di quei corpi rigidi.

Nella prima stesura del piano questa separazione era giustificata dal determinismo (la fisica di Unreal non è riproducibile tra esecuzioni). Caduto il determinismo (ADR-001), la decisione va rimotivata — e regge lo stesso, per ragioni più forti.

## Decisione

**Lo stato-verità del mondo, quello persistente e salvabile, vive nei campi della griglia e nelle popolazioni di dati. Mai nei corpi fisici.**

La fisica ha due ruoli legittimi, entrambi subordinati:

1. **Presentazione.** Un albero che la simulazione ha *deciso* morto cade con Chaos. La caduta è spettacolo; la morte è dato.
2. **Sorgente di eventi discreti.** Una frana o un crollo possono *emettere* un evento che rientra nella verità (es. danno all'integrità di una struttura). Questo feedback è ora consentito — il determinismo non lo vieta più — purché resti discreto e registrato nell'`EventLog`, mai un flusso continuo di stato.

Il vento ambientale sulla vegetazione si realizza con parametri di materiale (World Position Offset) e Niagara, guidati dal campo vento — **non** con fisica per-albero.

## Alternative considerate

**Fisica come verità.** Scartata per tre motivi indipendenti, ognuno sufficiente:
- *Persistenza.* Un mondo la cui verità sta in migliaia di corpi rigidi non è serializzabile con leggerezza. Il salvataggio ("il mondo ricorda", ADR-004) diventerebbe enorme e fragile.
- *LOD di simulazione.* La Bibbia impone (§4) dettaglio pieno vicino e gestione sintetica lontano. Un mondo-fisica non può essere "sintetizzato" a distanza: o simuli i corpi, o non esistono.
- *Costo.* Migliaia di rigidbody attivi permanentemente sono insostenibili, a maggior ragione in time-lapse a 600×.

**Nessuna fisica.** Scartata: la fisica è un moltiplicatore di credibilità enorme a costo contenuto, purché confinata alla presentazione.

## Conseguenze

**Positive.** Aggiungere fisica in futuro è sempre *additivo*, mai un refactor: nulla dipende da essa. Il salvataggio resta piccolo e regolare (array di float + array di struct). Il time-lapse a velocità estreme è possibile perché non c'è nulla di fisico da simulare, solo numeri da avanzare.

**Negative, accettate.** Alcuni effetti richiederanno di orchestrare due mondi (la decisione nella simulazione, la messa in scena nella fisica) invece di lasciar fare alla fisica. È lavoro in più, ed è il prezzo giusto.

**Regola pratica quotidiana.** Ogni volta che stai per scrivere «lo stato X dipende dal risultato di una collisione / di una simulazione fisica», fermati: probabilmente X appartiene ai campi, e la fisica deve solo mostrarlo.
