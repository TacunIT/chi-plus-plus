# C'hi++ — stato dei lavori

Raccolta compilata il 1 ottobre 2026 a partire da:

- chat «chi++» (id 151350c8…, ultimo aggiornamento 5 luglio 2026): non leggibile direttamente (bloccata da un classificatore di sicurezza), recuperata solo per frammenti tramite ricerca;
- chat «chi-plus-plus-2» (id 10bb6218…, ultimo aggiornamento 11 luglio 2026, 498 messaggi): recuperata per ricerca mirata e per il riepilogo finale, non letta integralmente;
- `TODO.md`, `CHANGELOG.md` e struttura del repository alla versione 2.0.7 (21 settembre 2026).

**Cautela**: le chat sono molto lunghe e non ho potuto rileggerle per intero. Prima di cancellarle, controllare che questo elenco contenga tutto ciò che interessa.

---

## 1. Convenzioni e decisioni prese

### Testo italiano (non vanno segnalate come errori)

- «qual'è» con l'apostrofo: scelta stilistica dichiarata nel README, non un errore.
- Due puntini di sospensione invece di tre: intenzionale.
- «sé» sempre accentato, anche in «sé stesso».
- Plurale delle parole in -io (*principî* oppure *dominii*): decisione ancora aperta; nel testo possono comparire entrambe le forme e non è un bug.
- «su di lei» nel Prologo è riferito a «figura» (femminile): concordanza corretta.
- «due terzi della mia vita» (13 anni su 22, arrotondando 22÷3×2=14): approssimazione accettata, non un errore.

### Metodo di revisione e traduzione

- Un capitolo per volta, un prompt per capitolo (per evitare i limiti del modello).
- Per ogni capitolo: refusi e grammatica; errori tecnici nel codice C++ (sintassi, logica, output dichiarato diverso da quello reale); incoerenze interne della dottrina; poi traduzione in inglese.
- Il lavoro sui file va fatto dall'autore sul proprio repository: Claude fornisce comandi bash, patch o testi, non modifica una copia propria.
- Nessuna proposta Python; script da riga di comando solo in bash.
- Nessun contenuto creativo per libri e racconti: solo informazioni oggettive e verificabili.

### Codice degli esempi

- Il codice è nella lingua del capitolo: nomi di classi, variabili, commenti e stringhe di output vanno tradotti in `src/cpp-en/`. Questa regola sostituisce la precedente («codice sempre in italiano»).
- Ordine di lavoro su ogni capitolo, un file per volta:
  1. rinominare in inglese i file `.cpp`/`.sql` inclusi;
  2. tradurre il contenuto dei file inclusi;
  3. aggiornare nel `.md` i nomi in `include_relative` e l'output riportato nel testo.
- I nomi file inglesi seguono lo slug del capitolo (es. `conditional-instructions-switch.cpp`, `stream-*`).
- I segnaposto «Pippo/Pluto» diventano «Foo/Bar». Nell'esempio `polymorphism-operators.cpp` la stringa è «Foobar» (`Foo` + `ba` + `r` + `'!'`).
- I riferimenti ai dati Jekyll sono `site.data.canaro-it.*` e `site.data.canaro-en.*`.
- Vincolo di coerenza: le costanti `POS_*` e la variabile `pianeta` sono condivise dai capitoli 19 e 20; se si traducono in uno, vanno risincronizzate nell'altro.
- La poesia tedesca dell'Epilogo resta in tedesco anche nell'edizione inglese; correzione «zu Treffen» → «zu treffen».
- Nell'introduzione l'ultima frase dice «vivremo»; in inglese «we will live».

### File di servizio e repository

- README, MANIFEST, CONTRIBUTING e simili sono in inglese come lingua predefinita; l'italiano sta in file separati con suffisso (`README.it.md`).
- Il README è stato riordinato (titolo con il nome del progetto, badge di versione, link al manuale online); la sezione «Documentazione» è stata rimossa di proposito.
- L'introduzione (capitolo 4) è stata unificata dalle due versioni scritte separatamente, verificata e tradotta.
- Per la stampa è stata scelta una regola CSS `@media print` che nasconde `HEADER`, `FOOTER` e `NAV`, aggiunta in fondo a `_sass/stili.scss`. Scartate: layout Jekyll dedicati per la stampa e doppia configurazione con `site.build_stampa`.
- La directory `_atti` è fuori da Git (`.gitignore`) ed esiste solo in locale. La history è stata riscritta con `git filter-repo` (da 1915 a 1893 commit), dopo un backup su un server secondario. Force-push su `master` e `redazione` con circa 230 tag.
- Push eseguito con `git push origin HEAD:master --tags`. In quella sessione `master` e `redazione` risultavano allineati sul commit `b6c1c883`.

---

## 2. Stato della traduzione

- Capitoli tradotti e allineati secondo il `CHANGELOG`: 14–21 (v2.0.4), 22–24 (v2.0.5), 25 (v2.0.6). Capitoli 26, 27 e 29 verificati già completi.
- Il capitolo 28 (Ringraziamenti) non è stato verificato nella sessione.
- Da tradurre: `MANIFEST.md` (173 righe) e `CHANGELOG.md`. `CONTRIBUTING.md` nel repository è vuoto (0 righe).

---

## 3. Da fare

### Già nel `TODO.md` del repository (v2.0.7)

Traduzione:

1. Scegliere una fonte per Esodo 32:27 (capitolo Operatori): ora è una resa in stile KJV senza edizione di riferimento.

Redazione:

2. Verificare l'ammissibilità delle «Leggi» dello Spazionismo.
3. Valutare la trasformazione di VUE da applicazione Java ad applicazione Web (prima studiarne il codice).
4. Uniformare il codice degli esempi, con intestazione e commenti anche nei primi esempi.
5. Aggiungere la descrizione delle librerie software alla prima occorrenza.

Verifiche:

6. Differenza fra verità epistemica e verità realista in Filosofia di House, pag. 100 e seguenti.
7. Teoria di Wittgenstein sulla metafisica come uso pervertito del linguaggio.
8. Potere educativo della letteratura rispetto alla filosofia (Simpson 243; Nussbaum citato).
9. Refuso «mostraPianeti» al posto di «mostraPianeta» nel commento di `istruzioni-iterative-for.cpp` / `iterative-instructions-for.cpp`.
10. Refuso «sel pianeta» al posto di «del pianeta» in `pianeti-while-bool.cpp`.
11. Refuso «valri iniziali» al posto di «valori iniziali» in `classi-struttura-orario.cpp`.
12. `#include <iomanip>` superfluo in `classi-punto.cpp` e `classi-pesce.cpp` (presente anche negli originali italiani).
13. Aggiungere l'intestazione `/** @file ... */` a otto file di `src/cpp-en/`: `conditional-instructions-switch.cpp`, `cplusplus-class.cpp`, `cplusplus-increment.cpp`, `data-types-main.cpp`, `data-types-pointers.cpp`, `iterative-instructions-for.cpp`, `program-structure-argc-argv.cpp`, `test.cpp`; controllare anche i file in `src/cpp-it/`.

I punti 9–12 sono stati scoperti durante la traduzione; il `CHANGELOG` della 2.0.7 dice «corretti refusi nel testo italiano», quindi conviene riverificare quali siano ancora aperti.

### Emersi nelle chat e NON presenti nel `TODO.md`

14. Flag `hardfail` nella tabella `iostate` del capitolo Stream: non fa parte dello standard C++ moderno (solo `goodbit`, `eofbit`, `failbit`, `badbit`); stabilire se è terminologia storica voluta o un refuso. L'autore aveva detto «metti nel todo».
15. Tre note orfane nel capitolo 27 (Note): decidere se agganciarle al testo o rimuoverle.
16. Alcuni bug di compilazione preesistenti negli esempi dei capitoli 19–25 sono stati in gran parte corretti; resta da verificare l'elenco di quelli residui.
17. Uniformità `~x` / `~ x`: in italiano si era deciso di tenere lo spazio; non deciso se allineare l'inglese (attualmente `~x`).
18. Verificare il capitolo 28 (Ringraziamenti).
19. Tradurre `MANIFEST.md` e `CHANGELOG.md`.
20. Stato incerto: la patch `correzioni-link.patch` (18 file, nuovi slug inglesi nei cross-reference) non risultava confermata come applicata; la voce «Correzione dei link nel testo» nel `CHANGELOG` 2.0.3 suggerisce di sì.
21. Nel clone attuale di `origin` esiste solo `master`; le chat parlano anche di `redazione` e `traduzione`. Controllare che i branch non siano andati persi.

### Script di generazione PDF (rimandato)

Aggiornare `bin/crea-pdf.sh` prendendo come modello lo script del progetto. Punti aperti raccolti nella chat «chi++»:

- `_sass/pdf.css` esiste (verificato) ma va controllato che sia aggiornato.
- Struttura degli URL: oggi l'HTML buildato sta in `docs/it/<slug>.html` e `docs/en/<slug>.html`; la vecchia directory `docs/man` non esiste più.
- Lettura dell'ordine dei capitoli da `_config.yml` (`collections.<lingua>.order`) senza Python: la bozza precedente usava PyYAML e va riscritta solo in bash (`sed`/`grep`).
- Un PDF per lingua per chiamata (`./crea-pdf.sh it|en`) oppure entrambi: da confermare.
- Reintegrare o no la copertina separata (`_pdf/copertina.html`).
- Scegliere il motore: `wkhtmltopdf` (usato oggi, con intestazioni, margini e copertina) oppure WeasyPrint.
- Statistiche parole separate per lingua e nome del PDF con la versione.
- La bozza ibrida della vecchia chat non è stata testata e non è nel repository.
- `bin/bump-version.sh` del repository è una versione più vecchia di quella del progetto (conferma prima del push, `git push origin HEAD:master --tags`, controlli di sicurezza): decidere se aggiornarla.
