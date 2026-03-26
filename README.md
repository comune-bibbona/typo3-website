# typo3-website
Typo3 CMS Open Source Code

## Tema per TYPO3 che implementa Bootstrap Italia configurabile attraverso modulo di backend

## Dipendenze
- TYPO3 12.4.7
- Bootstrap Italia 2.0.9

## Strutture Gruppi di Backend
| Gruppo | Permessi | Descrizione |
|:-------|:---------|:------------|
| **ruolo-news** | Modulo News, tabella `tx_news_domain_model_news`, visibilità pagina | Creazione e modifica sezione news |
| **ruolo-pagine-contenuti** | Moduli Pagina/Lista/Media, tabelle `pages`/`tt_content`, modifica pagina/contenuto | Modifica e update pagine |
| **ruolo-contenitori-speciali** | Tabelle estensioni per bandi/concorsi/avvisi | Gestione avvisi pubblici, bandi di gara, concorsi, aggiudicazioni |

### 2. Gruppi di Area (Contesto)
Definiscono **dove** l'utente può operare (mount pagine).

| Gruppo               | Mount Pagine (DB Mount)              | Utenti                                                             |
|:---------------------|:-------------------------------------|:-------------------------------------------------------------------|
| **area-servizi**     | `/servizi/`                          | Ascani, Dipietra, giommetti, picheca                               |
| **area-documenti**   | `/Amministrazione/documenti-e-dati/` | Ascani, picheca, bonanno, Ceni, Dipietra, Gelli, giommetti, Menghi |
| **area-trasparenza** | `/trasparenza/`                      | bonanno, Ceni, Dipietra, Gelli, giommetti, Menghi                  |
| **area-news**        | `/novità/`                           | Ascani, picheca                                                    |

### 5. Access
Serve per poter configurare univocamente System-Access:

| Gruppo               | Utenti |
|:---------------------|:-------|
| **access-dbmount**     | tutti  |

### 4. File Mount (Unificato)
Tutti gli utenti hanno accesso allo stesso mount:

| Label | Percorso |
|:------|:---------|
| **Accesso completo fileadmin** | `fileadmin/` (o tutte le folder) |

## Mappatura Utenti-Gruppi

| Utente | Cosa Deve Fare | Gruppi di Ruolo | Gruppi di Area |
|:-------|:---------------|:----------------|:---------------|
| **Ascani** | News + pagine in servizi e documenti e dati | Editor News + Editor Pagine | AREA: Servizi + AREA: Documenti e Dati |
| **bonanno** | Pagine in Amministrazione/... e trasparenza + News + contenitori speciali | Editor News + Editor Pagine + Editor Contenitori Speciali | AREA: Trasparenza |
| **Ceni** | Pagine in Amministrazione/... e trasparenza + News + contenitori speciali | Editor News + Editor Pagine + Editor Contenitori Speciali | AREA: Trasparenza |
| **Dipietra** | Pagine in servizi e trasparenza + News + contenitori speciali | Editor News + Editor Pagine + Editor Contenitori Speciali | AREA: Servizi + AREA: Trasparenza |
| **Gelli** | Pagine in Amministrazione/... e trasparenza + News + contenitori speciali | Editor News + Editor Pagine + Editor Contenitori Speciali | AREA: Trasparenza |
| **giommetti** | Pagine in servizi e trasparenza + News + contenitori speciali | Editor News + Editor Pagine + Editor Contenitori Speciali | AREA: Servizi + AREA: Trasparenza |
| **Menghi** | Pagine in Amministrazione/... e trasparenza + News + contenitori speciali | Editor News + Editor Pagine + Editor Contenitori Speciali | AREA: Trasparenza |
| **picheca** | News + pagine in servizi e documenti e dati | Editor News + Editor Pagine | AREA: Servizi + AREA: Documenti e Dati |