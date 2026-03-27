# 5x1000 Open Data Italia

Il dataset completo del **5 per mille IRPEF italiano**, dal 2006 al 2024. Oltre **1 milione di record**, arricchiti con dati del **RUNTS** (Registro Unico Nazionale del Terzo Settore).

**[risultati5x1000.it](https://risultati5x1000.it)** — Piattaforma open data per il 5, 2 e 8 per mille.

## Dataset

| File | Contenuto | Dimensione |
|------|-----------|------------|
| `5x1000_2024.csv` | Anno fiscale 2024 — 90.626 enti | ~11 MB |
| `5x1000_open_data.csv.gz` | Completo 2006–2024 — 1.049.239 record | ~43 MB |
| `5x1000_open_data.db.gz` | SQLite con indice su CF + anno | ~113 MB |

Scarica i dataset: [risultati5x1000.it/open-data](https://risultati5x1000.it/open-data)

## Schema

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `anno` | int | Anno finanziario (2006–2024) |
| `codice_fiscale` | string | Codice fiscale dell'ente |
| `denominazione` | string | Nome dell'ente |
| `comune` | string | Comune sede legale |
| `provincia` | string | Sigla provincia |
| `regione` | string | Regione |
| `ets_onlus` | 0/1 | ETS / Onlus |
| `asd` | 0/1 | Associazione sportiva dilettantistica |
| `ricerca_scientifica` | 0/1 | Ricerca scientifica |
| `ricerca_sanitaria` | 0/1 | Ricerca sanitaria |
| `comuni` | 0/1 | Comune |
| `beni_culturali` | 0/1 | Beni culturali |
| `enti_gestori_aree_protette` | 0/1 | Aree protette |
| `numero_scelte` | int | Numero di firme ricevute |
| `importo_totale_erogabile` | float | Importo totale in euro |
| `runts_iscritto` | 0/1 | Iscritto al RUNTS |
| `runts_sezione` | string | Sezione RUNTS (ODV, APS, Impresa sociale, ...) |
| `runts_legale_rappresentante` | string | Legale rappresentante |
| `runts_data_iscrizione` | string | Data iscrizione RUNTS |

## Fonti

- **5 per mille**: Elenchi ufficiali dell'Agenzia delle Entrate
- **RUNTS**: Ministero del Lavoro e delle Politiche Sociali

## API

API REST gratuita con autenticazione via API key.

Documentazione: [risultati5x1000.it/docs](https://risultati5x1000.it/docs)

## Licenza

Questo dataset e distribuito con licenza **CC BY 4.0**.

Puoi usare, modificare e redistribuire i dati liberamente, anche per scopi commerciali, a condizione di citare la fonte:

```
Fonte: risultati5x1000.it — CC BY 4.0
```

## Autore

**Michelangelo Gigli** — [LinkedIn](https://www.linkedin.com/in/gigli-michelangelo/) · [risultati5x1000.it](https://risultati5x1000.it)
