# CLAUDE.md — Progetto Comune di Bibbona (bit3)

## Contesto progetto

Estensione TYPO3 12 (`EXT:bit3`) che implementa il tema Bootstrap Italia 2.0.9 per il sito istituzionale del **Comune di Bibbona**. Il design system segue le linee guida AGID per la PA italiana, con piena conformità WCAG sull'accessibilità.

- **Staging:** https://bibbona.aruba.archicoop.it
- **Produzione:** https://comune.bibbona.li.it
- **Repository:** GitHub del cliente (vincolo del finanziamento)

## Struttura del repository

```
bit3/                  # root del repo git
├── bit3/              # estensione TYPO3 (typo3conf/ext/bit3/ sul server)
│   ├── Classes/
│   ├── Configuration/
│   └── Resources/
└── README.md
```

**Tutto il lavoro di sviluppo deve stare dentro `bit3/`** (la cartella dell'estensione), con l'unica eccezione delle configurazioni di ambiente in `typo3conf/sites/*/config.yaml` che vengono gestite direttamente sui server.

## Dipendenze TYPO3

- TYPO3 12.4.x
- EXT:news ^9.0
- EXT:eventnews ^6.0
- Bootstrap Italia 2.0.9

## Deploy

Il deploy è **manuale**, in due step:

1. Sync su **staging** → verifica
2. Sync su **produzione**

Dopo ogni deploy, le operazioni da eseguire sul server tramite TYPO3 Install Tool sono:
- Flush cache PHP
- Aggiornamento schema DB
- Dump autoload / mount classi

Le cache aggiuntive (page cache, ecc.) si puliscono dal backend TYPO3.

## Convenzioni di codice

- Seguire le **TYPO3 Coding Guidelines** (PSR-12 per PHP)
- Rispettare le **linee guida AGID** sull'accessibilità (WCAG 2.1 AA)
- PHP: namespace `Archimede\Bit3\`
- Template: Fluid (`.html`)
- Configurazione: TypoScript (`.typoscript`) e YAML

## Cosa NON modificare

- File al di fuori di `bit3/` (nessuna modifica al core TYPO3 o ad altre estensioni)
- `typo3conf/sites/*/config.yaml` — configurazione di ambiente, gestita manualmente sui server
- Asset statici già compilati in `bit3/Resources/Public/` — non c'è un build system, modificare i sorgenti se presenti

## Sitemap XML

File: `bit3/Configuration/TypoScript/Library/CoreExtensions/seo.typoscript`.

Oltre a `pages` e `news`, il sitemap espone 6 sotto-sitemap per record news filtrati per cartella (e, per due di esse, per categoria): `finanza-progetto`, `avvisi-pubblici`, `bandi-gara`, `avvisi-aggiudicazione`, `bandi-avvisi`, `risultati-bandi`. Tutte usano `GeorgRinger\News\Seo\NewsXmlSitemapDataProvider`, stesso meccanismo del blocco `news`.

- I nomi delle sotto-sitemap sono il parametro `?sitemap=<nome>` e sono **immutabili dopo il primo deploy** (rinominarli crea una sitemap nuova in Search Console e lascia quella vecchia in errore).
- Nessun pid/pageId/categoria è hardcodato: le costanti vivono in `bit3/Configuration/TypoScript/constants.typoscript`, schema `containers.id_folder_<sezione>` (storage), `pages.id_<sezione>_detail` (pagina dettaglio), `categories.id_<nome>` (categoria). I valori di default nel repo sono quelli di **produzione**; lo **staging viene popolato manualmente** sui rispettivi ambienti (stesso principio dei `config.yaml` di sito).
- `bandi-avvisi` e `risultati-bandi` condividono lo stesso storage (`id_folder_bandi_avvisi` / `id_folder_risultati_bandi`, stesso valore per costruzione) e si distinguono solo tramite `additionalWhere` su `sys_category_record_mm` (categoria "bandi" presente, categoria "risultati" assente/presente). Le query qualificano sempre `tablenames`/`fieldname`, perché la tabella MM è condivisa da più tabelle del sito.
- `recursive` replica il valore del blocco `news` (attualmente `3`). Se i record stanno direttamente nelle cartelle storage (senza sottocartelle), un `recursive` alto può far comparire in una sezione i record di un'altra cartella sorella: verificare l'albero prima di modificarlo.

## Gruppi backend e ruoli utente

Definiti nel README principale. I gruppi sono strutturati in:
- **Ruoli** (cosa si può fare): `ruolo-news`, `ruolo-pagine-contenuti`, `ruolo-contenitori-speciali`
- **Aree** (dove si può operare): `area-servizi`, `area-documenti`, `area-trasparenza`, `area-news`
- **Accesso DB mount**: `access-dbmount` (tutti gli utenti)