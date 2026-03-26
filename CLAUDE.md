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

## Gruppi backend e ruoli utente

Definiti nel README principale. I gruppi sono strutturati in:
- **Ruoli** (cosa si può fare): `ruolo-news`, `ruolo-pagine-contenuti`, `ruolo-contenitori-speciali`
- **Aree** (dove si può operare): `area-servizi`, `area-documenti`, `area-trasparenza`, `area-news`
- **Accesso DB mount**: `access-dbmount` (tutti gli utenti)