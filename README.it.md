# I bilanci delle imprese francesi

[Français](README.md) · **Italiano** · [Apri il notebook](olap.ipynb)

## 1. Quante imprese ci sono in Italia e in Francia?

| Anno | Italia | Francia |
|---|---:|---:|
| 2021 | 4.466.356 | 4.493.109¹ |
| 2022 | 4.587.208 | 4.906.972 |
| 2023 | 4.625.476 | 5.173.617 |
| 2024 | **4.652.416** | **5.445.577** |

Fonte [Eurostat, statistiche strutturali sulle imprese](https://ec.europa.eu/eurostat/databrowser/view/sbs_ovw_act/default/table), [estrazione del 16 dicembre 2026](<https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/sbs_ovw_act?lang=en&geo=IT&geo=FR&indic_sbs=ENT_NR&nace_r2=B-S_X_O_S94&untilTimePeriod=2024>), dati aggiornati il 30 settembre 2026. Indicatore ENT_NR, NACE Rev. 2 da B a S, esclusi O e S94. Il perimetro comprende industria, costruzioni e servizi di mercato. ¹ Eurostat segnala una discontinuità nella serie francese nel 2021.

Per confrontare i due paesi usiamo la [definizione statistica di impresa](https://ec.europa.eu/eurostat/web/structural-business-statistics/information-data). Una sola impresa può comprendere più unità legali. Passando ai microdati francesi cambiano sia la popolazione sia l’unità di conto.

## 2. Tre file, 5,78 GB. Ci sono tutte le imprese?

| Archivio | Righe | Che cosa si conta |
|---|---:|---|
| Sirene · unità legali | 30.397.333 | 16.898.312 attive e 13.499.021 cessate |
| Sirene · stabilimenti | 44.706.905 | 16.986.018 attivi e 27.720.887 chiusi |
| Signaux Faibles · bilanci INPI | 6.368.964 | 1.560.240 SIREN distinti su più esercizi |

I due stock Sirene pubblicati il 1° dicembre 2026 descrivono il registro al **30 novembre 2026**. Comprendono anche imprenditori individuali, associazioni ed enti pubblici. Insee conserva nel registro anche cessazioni e chiusure dal 1973. Le date di creazione possono essere anteriori. Per ricostruire le variazioni di stato nel tempo servono i file storici.

**Il terzo file copre solo una parte delle unità legali.** Nel 2024 contiene 590.171 righe, compresi 3.055 consolidati. Nei modelli individuali si contano 586.066 SIREN distinti. Dopo i controlli restano 296.561 unità, il 50,60% di questi SIREN. Dividere per il totale Eurostat darebbe una percentuale priva di significato economico.

Il notebook censisce tutte le date. Prima del 2016 la copertura è ridotta. Il 2025 conta appena 78.541 righe nell’estrazione del febbraio 2026. Due date isolate riportano 1919 e 2029. Per l’analisi usiamo le chiusure **2016–2024**, senza presumere una copertura costante.

## 3. Cosa racconta il registro francese?

| Stabilimenti attivi per unità legale attiva | Unità legali | Stabilimenti attivi |
|---|---:|---:|
| Nessuno | 1.608.130 | 0 |
| Uno | 14.374.525 | 14.374.525 |
| Due o più | 915.657 | 2.611.434 |

Le unità attive con più stabilimenti attivi sono il 5,42% e raccolgono il 15,37% degli stabilimenti attivi collegati a unità attive. I restanti 59 stabilimenti attivi del file sono collegati a unità cessate. L’analisi demografica nel notebook separa le generazioni di iscrizione, le divisioni di attività, le forme giuridiche e le classi di addetti. La fotografia amministrativa da sola non misura la sopravvivenza delle imprese.

## 4. Crescono o diminuiscono i ricavi?

| Esercizio | Bilanci selezionati | Ricavi, mld € | EBIT, mld € | Utile netto, mld € | In perdita | Ricavi a parità di soggetti¹ |
|---|---:|---:|---:|---:|---:|---:|
| 2020 | 433.931 | 2.427,11 | 72,13 | 88,14 | 28,68% | −5,85% |
| 2021 | 400.042 | 2.573,17 | 130,15 | 202,05 | 23,94% | +9,95% |
| 2022 | 360.091 | 2.744,29 | 154,57 | 204,63 | 26,31% | +12,55% |
| 2023 | 351.508 | 2.910,74 | 146,63 | 202,31 | 26,48% | +3,74% |
| 2024 | 296.561 | 2.732,27 | 140,65 | 209,95 | 26,68% | +0,74% |

¹ Variazione nominale sull’anno precedente. Ogni coppia di anni ha un proprio insieme di SIREN comuni. Il fatturato comprende scambi tra imprese e non misura il PIL.

Nel 2024 la somma dei ricavi scende del **6,13%** nel campione a composizione variabile. Se seguiamo le stesse **227.577 unità** nel 2023 e nel 2024, i ricavi crescono dello **0,74%**. La prima variazione incorpora anche il calo del numero di bilanci osservati.

![Francia, numerosità del campione dal 2016 e quota in perdita per fascia di ricavi nel 2024](france.png)

## 5. Dimensione, attività e natura giuridica in Francia

| Ricavi 2024 | Unità | In perdita | Margine netto mediano |
|---|---:|---:|---:|
| Meno di 500 mila € | 156.109 | 31,69% | 5,63% |
| Da 0,5 a meno di 2 milioni | 58.779 | 22,29% | 4,12% |
| Da 2 a meno di 10 milioni | 50.115 | 20,31% | 3,39% |
| Da 10 a meno di 50 milioni | 23.145 | 20,20% | 2,42% |
| Da 50 milioni | 8.413 | 20,02% | 2,21% |

Nel campione la quota in perdita diminuisce con la dimensione. Anche il margine netto mediano diminuisce. Le due misure descrivono aspetti diversi della distribuzione. Le fasce di ricavi non identificano la qualifica europea di PMI.

| Divisioni NAF selezionate, 2024 | Unità | Ricavi, mld € | In perdita |
|---|---:|---:|---:|
| 43 · Lavori di costruzione specializzati | 24.698 | 87,23 | 18,90% |
| 46 · Commercio all’ingrosso, esclusi autoveicoli e motocicli | 19.153 | 601,29 | 21,90% |
| 47 · Commercio al dettaglio, esclusi autoveicoli e motocicli | 24.358 | 230,94 | 26,90% |
| 68 · Attività immobiliari | 20.293 | 37,38 | 40,61% |

| [Forme giuridiche Insee](https://www.insee.fr/fr/information/2044890) selezionate | Unità | In perdita | Margine netto mediano |
|---|---:|---:|---:|
| 5710 · SAS | 166.378 | 26,30% | 3,95% |
| 5499 · Altre SARL | 109.642 | 26,59% | 4,07% |
| 5202 · Société en nom collectif | 4.697 | 50,97% | −0,25% |

Le forme sono quelle francesi osservate nello stock 2026. Queste differenze risentono della composizione per settore e dimensione e della disponibilità dei bilanci.

## 6. Una domanda per Roma, una risposta da Parigi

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

I file sono distribuiti con [Licence Ouverte 2.0](https://github.com/etalab/licence-ouverte/blob/master/LO.md). I calcoli seguono il [dizionario BCE/INPI](<https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/ratios_inpi_bce>) degli [indicatori finanziari](https://www.data.gouv.fr/datasets/ratios-financiers-bce-inpi).

Riuso indipendente dei file francesi indicati in tabella, senza avallo ufficiale. La licenza permette copia, trasformazione, diffusione e uso commerciale con attribuzione e data di aggiornamento. Il repository pubblica elaborazioni aggregate. Chi tratta dati personali deve rispettare il RGPD e tenere conto dello stato di diffusione aggiornato indicato da Insee. Per [Eurostat](https://ec.europa.eu/eurostat/help/copyright-notice) valgono condizioni proprie. La licenza dei dati non attribuisce una licenza al codice: codice e testi di questo repository sono distribuiti con [licenza MIT](LICENSE).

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
- **Geografia.** Sede e attività al 30 novembre 2026, anche per gli esercizi precedenti. Ogni SIREN conta una volta per esercizio. La sede non identifica i cantieri. I risultati descrivono il campione e non si possono estendere a tutte le imprese.
