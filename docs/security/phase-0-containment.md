# Contenimento del repository - Fase 0

**Stato:** contenimento parziale; restano aperte la risposta all'incidente e la verifica del deployment.

## Verificato e affrontato in questa modifica

- Il repository GitHub è pubblico e il suo albero corrente contiene un file di database SQLite. Il contenuto del database non è stato aperto, copiato o incluso in questo rapporto.
- Il file del database è rimosso dall'albero corrente. I database SQLite e i relativi file journal sono ora ignorati per impedirne il reinserimento accidentale.
- Il file di impostazioni Visual Studio specifico dell'utente, già tracciato, è rimosso; la regola `*.user` esistente ne impedisce il nuovo inserimento.

La rimozione dall'albero corrente non elimina il file dai commit precedenti, fork, cloni, cache o artefatti già scaricati.

## Verifiche necessarie prima di dichiarare completo il contenimento

1. Un responsabile del repository e uno del deployment devono determinare se il database esposto o una configurazione di deployment contenessero credenziali o dati personali. Usare un processo di risposta agli incidenti approvato e con accessi controllati; non copiare tali valori in issue, pull request, log o repository.
2. Revocare e ruotare le credenziali che potrebbero essere state esposte e verificare la rotazione con i rispettivi owner.
3. Concordare ed eseguire un'eventuale bonifica coordinata della cronologia. Riscrivere la cronologia pubblica può interrompere il lavoro dei collaboratori e non invalida cloni o copie già esistenti.
4. Verificare che la document root del sito e gli artefatti di build non espongano database o file journal. URL del sito e configurazione di hosting non erano disponibili durante questa modifica.
5. Prima del deployment, predisporre il database applicativo con il processo sicuro approvato. Non ripristinare il database dalla cronologia Git pubblica.

Questo documento registra solo le verifiche sul repository. Non afferma che la rotazione delle credenziali, la bonifica della cronologia o la verifica in produzione siano state eseguite.
