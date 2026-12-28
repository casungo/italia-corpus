# Italia Corpus

**Italian law as Git history.** Leggi gli atti italiani in Markdown, confronta
le versioni con Git o scarica il corpus per interrogarlo in locale.

## Trovare un atto

Nel ramo `main`, [atti/](atti/) contiene i testi dello snapshot Normattiva.
Cerca l’URN in [urn-index.json](urn-index.json) per trovare il percorso del file.
Un codice redazionale può corrispondere a più atti. Ogni file si apre con un
blocco YAML (frontmatter v4) che riporta URN, codice redazionale, stato dell’atto,
fonte della versione e date note di entrata in vigore e abrogazione.

Le [collezioni](collections/) raggruppano gli atti per provenienza. Uno stesso
atto può appartenere a più collezioni. Il [manifest](manifest.json) riporta i
conteggi, le edizioni delle fonti e gli eventuali testi conservati da snapshot
precedenti (`fallbacks`). Il [delta](delta.json) riepiloga le variazioni.

## Seguire le modifiche dal 1970 al 2026

Il ramo [history](https://github.com/casungo/italia-corpus/tree/history) parte dai
testi documentati al 1° gennaio 1970. I commit successivi seguono la pubblicazione
degli originali e la decorrenza delle versioni. La pipeline verifica i testi e le
date rispetto alle fonti disponibili. La cronologia può avere lacune.

Per vedere le modifiche al Codice civile in un clone di `casungo/italia-corpus`:

```sh
git log -p origin/history -- atti/042U0262.md
```

I tag `snapshot-AAAA-MM-GG` identificano invece le edizioni del corpus. La data
dello snapshot da sola non dimostra che un testo fosse vigente quel giorno.

## Scaricare e interrogare i dati

Le [release GitHub](https://github.com/casungo/italia-corpus/releases) includono
Markdown compresso, documenti e passaggi in JSONL e Parquet, un database SQLite
con ricerca FTS5, manifest, indici, delta e condizioni delle fonti.
Verifica gli archivi con `SHA256SUMS`. La [CLI](https://github.com/casungo/italia-corpus-pipeline)
ricompone automaticamente gli allegati divisi in più parti.

Su [Hugging Face](https://huggingface.co/datasets/casungo/italia-corpus) scegli
`normattiva` per gli snapshot italiani, `gazzetta` per i testi della Gazzetta
Ufficiale o `eurlex` per regolamenti e direttive UE in italiano.
Le configurazioni hanno date di aggiornamento indipendenti.

## Perché un fork

Ho fatto questo fork di [ahmeabd/italia-corpus](https://github.com/ahmeabd/italia-corpus)
perché l’idea di seguire le leggi con Git era buona, ma non mi piaceva come veniva
gestito il progetto originario né l’affidabilità dei controlli. Ho ricostruito la
pipeline per bloccare le pubblicazioni in caso di errori, verificare la cronologia
e conservare i testi di più fonti con la loro provenienza.

Il corpus è una rielaborazione informativa non ufficiale. Consulta le
[condizioni delle fonti](SOURCE_CONDITIONS.md) prima di ridistribuirlo.
