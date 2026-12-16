# I bilanci delle imprese francesi

[Français](README.md) · **Italiano** · [Apri il notebook](olap.ipynb)

Quante imprese di costruzione di edifici a Roma hanno chiuso in perdita per tre anni consecutivi? Per capire quali dati servirebbe pubblicare per rispondere, abbiamo fatto il calcolo a Parigi.

**33 su 310**. Sono le unità legali in perdita nel 2022, 2023 e 2024 tra quelle presenti nel campione parigino per tutti e tre gli esercizi. Se guardiamo al solo 2024, sono in perdita **161 su 525**, il **30,67%**. Il denominatore cambia perché la prima domanda richiede tre bilanci per lo stesso SIREN.

## Cosa si può fare con tre file aperti

Il [notebook](olap.ipynb) costruisce un cubo OLAP in DuckDB. Si può passare dalla Francia a un arrondissement, isolare un settore e cambiare voce di bilancio senza scaricare altri file.

![Parigi nel 2024. La quota in perdita passa dal 35,51% sotto 500 mila euro di ricavi al 12,50% da 50 milioni in su. L’ottavo arrondissement conta 140 sedi.](paris-41-2024.png)

| Domanda · Parigi, divisione 41, 2024 | Risultato nel campione |
|---|---:|
| Territorio · quante sedi nell’ottavo arrondissement? | 140, di cui 47 in perdita |
| Attività · quanto fatturano le imprese di costruzione di edifici? | 3.491,18 milioni di euro |
| Dimensione · quante imprese in perdita sotto i 500 mila euro di ricavi? | 87 su 245 |
| Ragione sociale · quante società commerciali a diffusione pubblica hanno «CONSTRUCTION» nella denominazione? | 14 SIREN distinti |
| Voce di bilancio · qual è il risultato operativo mediano di queste 14 società? | 2.926 euro |

Il nome serve per la ricerca. Il SIREN distingue gli omonimi. La divisione **41** è quella della NAF francese, revisione 2. Per confrontarla con l’ATECO italiana occorre verificare le versioni delle due classificazioni.

## Perché per Roma manca il risultato

Il [Registro Imprese](https://www.registroimprese.it/bilancio-d-esercizio/) permette di ottenere il bilancio di una società. Per rifare il calcolo a Roma occorre scaricare in blocco i bilanci di più esercizi, con una chiave comune all’anagrafica. Nell’[offerta italiana di dati di elevato valore](https://hvdataset.infocamere.it/) non abbiamo trovato questo archivio. Il [Vademecum AgID del luglio 2026](<https://open.gov.it/sites/default/files/media/documents/2026-07/Vademecum%20sull%E2%80%99importanza%20dei%20dati%20di%20elevato%20valore%20in%20ottica%20di%20governo%20aperto%20-%20AgID%20%28%20Versione%201.4%29_1.pdf>), a pagina 16, segnala che su questo canale i documenti contabili non sono ancora disponibili.

Il confronto riguarda la possibilità di ripetere l’analisi. Non permette di stabilire in quale delle due capitali le imprese stiano meglio.

## Fonti e versioni

| Fonte aperta | Contenuto utilizzato | Scarica |
|---|---|---|
| [Insee · Sirene](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret) · 1° dicembre 2026 | Unità legali, SIREN, attività principale, denominazione e regime di diffusione | [Parquet · 722 MB](https://static.data.gouv.fr/resources/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret/20261201-075253/stock-stockunitelegale-parquet.parquet) |
| [Insee · Sirene](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret) · stessa data | Stabilimenti, SIRET, SIREN, sede, comune e stato amministrativo | [Parquet · 2,24 GB](https://static.data.gouv.fr/resources/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret/20261201-075748/stock-stocketablissement-parquet.parquet) |
| [Signaux Faibles · dati INPI](https://www.data.gouv.fr/datasets/donnees-financieres-detaillees-des-entreprises-format-parquet) · 10 febbraio 2026 | SIREN, chiusura, modello, riservatezza e voci dei prospetti fiscali | [Parquet · 2,82 GB](https://static.data.gouv.fr/resources/donnees-financieres-detaillees-des-entreprises-format-parquet/20260210-082327/export-detail-bilan.parquet) |

I file sono distribuiti con [Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). I calcoli seguono il [dizionario BCE/INPI](<https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/ratios_inpi_bce>) degli [indicatori finanziari](https://www.data.gouv.fr/datasets/ratios-financiers-bce-inpi).

## Riprodurre e modificare l’analisi

Servono Python 3.11, circa 5,8 GB di download e spazio per il database e i file temporanei. Dalla cartella del repository, con un ambiente virtuale attivo, eseguire questi comandi.

```bash
python -m pip install jupyterlab duckdb==1.4.3 pandas==2.2.3 matplotlib==3.10.8 requests
jupyter lab olap.ipynb
```

Eseguire tutte le celle. Il notebook verifica le impronte SHA256 e crea `data/france.duckdb`. Per studiare l’informatica nella sezione 4 sostituire `division="41"` con `division="62"`. Nella sezione 7 si può scegliere tra `ca`, `ebit` e `resultat`. I dati rimangono sulla macchina di chi esegue il notebook.

## Perimetro e limiti

- **Selezione.** Nel 2024 entrano nel campione 296.561 dei 586.066 SIREN francesi presenti nei modelli individuali C e S. Una sola riga per SIREN e anno, diffusione pubblica, fatturato positivo, risultato netto e operativo disponibili. I consolidati sono esclusi.
- **Importi.** Nel modello C, fatturato FL, risultato operativo GG, utile HN oppure DI se HN manca. Si escludono le discordanze tra HN e DI. Nel modello S, somma delle voci 210, 214 e 218 se almeno una è presente, poi 270 e 310. Gli importi provengono dal Parquet e sono in euro correnti.
- **Geografia.** Sede e attività al 1° dicembre 2026, anche per gli esercizi precedenti. Ogni SIREN conta una volta per esercizio. La sede non identifica i cantieri. I risultati descrivono il campione e non si possono estendere a tutte le imprese.
