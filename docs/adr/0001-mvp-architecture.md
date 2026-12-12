# ADR 0001: architettura e perimetro MVP del refactor

- **Stato:** Proposta; richiede approvazione dei maintainer e del titolare del prodotto.
- **Data:** 12 dicembre 2026
- **Issue:** [#4 — decisioni architetturali e scope MVP](https://github.com/giovimori/Pharmacy-ASP/issues/4)
- **Dipendenze decisionali:** policy legale per la vendita online [#3](https://github.com/giovimori/Pharmacy-ASP/issues/3).

## Contesto

Il progetto attuale è un'applicazione ASP.NET Core MVC con persistenza SQLite. Il refactor deve separare il client dalle API, fornire persistenza transazionale adatta agli ordini e definire un percorso di migrazione verificabile. Le categorie vendibili e i flussi di checkout non sono approvati finché la revisione legale non è completata.

## Decisioni proposte

1. **Backend:** mantenere C# e ASP.NET Core, aggiornando il target a .NET 10 LTS; esporre API REST documentate con OpenAPI.
2. **Persistenza:** usare PostgreSQL con EF Core e migrazioni versionate; non usare un database contenente dati applicativi come artefatto versionato o asset di deploy.
3. **Identità:** usare ASP.NET Core Identity e autorizzazione server-side per ruoli e ownership. Per il browser usare cookie `HttpOnly`, `Secure`, `SameSite` appropriati e protezione CSRF; non conservare token di sessione in `localStorage`.
4. **Frontend:** usare React e TypeScript, consumando un client generato dal contratto OpenAPI.
5. **Comunicazione:** preferire un'origine pubblica unica o un reverse proxy, così da ridurre la complessità CORS e rendere coerente la gestione cookie/CSRF.
6. **Pagamenti:** delegare la gestione dei dati carta a un PSP approvato; il backend conserva solo gli identificativi e gli stati necessari.
7. **Ambienti:** usare Docker Compose per sviluppo e test locali; la topologia di produzione, il secret store e il provider non sono scelti da questo ADR.

## Perimetro MVP proposto

**Incluso, subordinatamente ai gate legali e operativi:**

- consultazione del catalogo classificato e approvato;
- account e autorizzazione per cliente e amministratore;
- carrello lato server con ricalcolo dei prezzi;
- gestione concorrente delle disponibilità e delle riserve;
- checkout e pagamento tramite PSP solo dopo approvazione legale e operativa;
- strumenti essenziali di amministrazione, test, osservabilità, backup e ripristino.

**Escluso fino a decisione separata:** vendita di categorie non validate, medicinali soggetti a prescrizione online, marketplace multi-venditore, dati carta nel sistema, app native e integrazioni non necessarie al percorso MVP.

## Conseguenze e rischi

- La scelta mantiene il linguaggio e l'ecosistema EF Core esistenti, ma richiede migrazione del database e del frontend.
- PostgreSQL e migrazioni richiedono un ambiente di test e un piano di cutover con riconciliazione.
- Cookie e origine unica riducono la superficie di gestione dei token nel browser, ma richiedono protezione CSRF e configurazione coerente del proxy.
- Nessun flusso di vendita deve essere abilitato sulla base di questa proposta senza approvazione legale e verifica delle autorizzazioni.
- I vincoli di hosting, RPO/RTO, monitoraggio e gestione dei segreti restano decisioni operative aperte.

## Approvazioni necessarie

| Ruolo | Decisione | Stato |
| --- | --- | --- |
| Maintainer tecnico | Stack, API, persistenza e identità | In attesa |
| Titolare del prodotto | Perimetro e criteri MVP | In attesa |
| Referente legale | Categorie e flussi di vendita | In attesa della revisione di [#3](https://github.com/giovimori/Pharmacy-ASP/issues/3) |
| Owner operations | Hosting, backup, restore e obiettivi di servizio | In attesa |
