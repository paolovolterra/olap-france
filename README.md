# Les comptes des entreprises françaises

**Français** · [Italiano](README.it.md) · [Ouvrir le notebook](olap.ipynb)

## 1. Combien d’entreprises en Italie et en France ?

| Année | Italie | France |
|---|---:|---:|
| 2021 | 4 466 356 | 4 493 109¹ |
| 2022 | 4 587 208 | 4 906 972 |
| 2023 | 4 625 476 | 5 173 617 |
| 2024 | **4 652 416** | **5 445 577** |

Source [Eurostat, statistiques structurelles sur les entreprises](https://ec.europa.eu/eurostat/databrowser/view/sbs_ovw_act/default/table), [extraction du 16 décembre 2026](<https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/sbs_ovw_act?lang=en&geo=IT&geo=FR&indic_sbs=ENT_NR&nace_r2=B-S_X_O_S94&untilTimePeriod=2024>), mise à jour le 30 septembre 2026. Indicateur ENT_NR, NACE rév. 2 de B à S hors O et S94. Le champ couvre l’industrie, la construction et les services marchands. ¹ Rupture de série en France en 2021.

L’[entreprise au sens statistique](https://ec.europa.eu/eurostat/web/structural-business-statistics/information-data) peut regrouper plusieurs unités légales. Le passage aux microdonnées françaises change le champ et l’unité de compte.

## 2. Trois fichiers, 5,78 Go. Toutes les entreprises ?

| Fichier | Lignes | Contenu |
|---|---:|---|
| Sirene · unités légales | 30 397 333 | 16 898 312 actives et 13 499 021 cessées |
| Sirene · établissements | 44 706 905 | 16 986 018 actifs et 27 720 887 fermés |
| Signaux Faibles · comptes INPI | 6 368 964 | 1 560 240 SIREN distincts sur plusieurs exercices |

Les deux stocks Sirene publiés le 1ᵉʳ décembre 2026 décrivent le répertoire au **30 novembre 2026**. Ils incluent des entrepreneurs individuels, des associations et des organismes publics. L’Insee conserve également des cessations et fermetures depuis 1973. Les dates de création peuvent être antérieures. Pour suivre les changements d’état, il faut les fichiers historiques.

**Le troisième fichier ne couvre qu’une partie des unités légales.** En 2024 il contient 590 171 lignes dont 3 055 comptes consolidés. Les modèles individuels représentent 586 066 SIREN distincts. Après contrôle, 296 561 sont retenus, soit 50,60 % de ces SIREN. Utiliser le total Eurostat comme dénominateur mélangerait des populations différentes.

Le notebook inventorie toutes les dates. Avant 2016, la couverture est faible. Pour 2025, l’extraction de février 2026 ne contient que 78 541 lignes. Deux dates isolées indiquent 1919 et 2029. L’analyse retient les clôtures **2016–2024**, avec une couverture variable.

## 3. Que révèle le répertoire ?

| Établissements actifs par unité légale active | Unités légales | Établissements actifs |
|---|---:|---:|
| Aucun | 1 608 130 | 0 |
| Un | 14 374 525 | 14 374 525 |
| Deux ou plus | 915 657 | 2 611 434 |

Les unités légales actives ayant plusieurs établissements actifs représentent 5,42 % des unités actives et concentrent 15,37 % de leurs établissements actifs. Les 59 autres établissements actifs sont rattachés à des unités cessées. Le notebook distingue les cohortes de création, les activités, les formes juridiques et les tranches d’effectifs. Cette photographie administrative ne suffit pas à mesurer la survie des entreprises.

## 4. Le chiffre d’affaires augmente-t-il ?

| Exercice | Comptes retenus | CA, Md€ | EBIT, Md€ | Résultat net, Md€ | En perte | Variation du CA à champ constant¹ |
|---|---:|---:|---:|---:|---:|---:|
| 2020 | 433 931 | 2 427,11 | 72,13 | 88,14 | 28,68 % | −5,85 % |
| 2021 | 400 042 | 2 573,17 | 130,15 | 202,05 | 23,94 % | +9,95 % |
| 2022 | 360 091 | 2 744,29 | 154,57 | 204,63 | 26,31 % | +12,55 % |
| 2023 | 351 508 | 2 910,74 | 146,63 | 202,31 | 26,48 % | +3,74 % |
| 2024 | 296 561 | 2 732,27 | 140,65 | 209,95 | 26,68 % | +0,74 % |

¹ Variation nominale par rapport à l’année précédente pour les SIREN communs aux deux exercices. La population change à chaque paire d’années. Le chiffre d’affaires inclut les échanges entre entreprises et ne mesure pas le PIB.

En 2024 le chiffre d’affaires cumulé baisse de **6,13 %** dans l’échantillon à composition variable. Pour les **227 577 unités** présentes en 2023 et 2024, il progresse de **0,74 %**. Le premier chiffre reflète aussi la diminution du nombre de comptes observés.

![France, nombre de comptes retenus depuis 2016 et part des unités déficitaires par tranche de chiffre d’affaires en 2024](france.png)

## 5. Taille, activité et forme juridique en France

| Chiffre d’affaires 2024 | Unités | En perte | Marge nette médiane |
|---|---:|---:|---:|
| Moins de 500 000 € | 156 109 | 31,69 % | 5,63 % |
| De 0,5 à moins de 2 M€ | 58 779 | 22,29 % | 4,12 % |
| De 2 à moins de 10 M€ | 50 115 | 20,31 % | 3,39 % |
| De 10 à moins de 50 M€ | 23 145 | 20,20 % | 2,42 % |
| À partir de 50 M€ | 8 413 | 20,02 % | 2,21 % |

La part des unités déficitaires et la marge nette médiane diminuent toutes deux avec la taille. Elles décrivent deux aspects différents de la distribution. Les tranches de chiffre d’affaires ne déterminent pas le statut de PME au sens européen.

| Sélection de divisions NAF, 2024 | Unités | CA, Md€ | En perte |
|---|---:|---:|---:|
| 43 · Travaux de construction spécialisés | 24 698 | 87,23 | 18,90 % |
| 46 · Commerce de gros hors automobiles et motocycles | 19 153 | 601,29 | 21,90 % |
| 47 · Commerce de détail hors automobiles et motocycles | 24 358 | 230,94 | 26,90 % |
| 68 · Activités immobilières | 20 293 | 37,38 | 40,61 % |

| [Catégories juridiques Insee](https://www.insee.fr/fr/information/2044890) sélectionnées | Unités | En perte | Marge nette médiane |
|---|---:|---:|---:|
| 5710 · SAS | 166 378 | 26,30 % | 3,95 % |
| 5499 · Autres SARL | 109 642 | 26,59 % | 4,07 % |
| 5202 · Société en nom collectif | 4 697 | 50,97 % | −0,25 % |

Les catégories sont celles du stock 2026. Ces écarts dépendent aussi de la composition par secteur et taille et de la disponibilité des comptes.

## 6. Une question posée à Rome, une réponse calculée à Paris

Combien d’entreprises de construction de bâtiments ont enregistré trois pertes de suite à Rome ? Pour comprendre ce qu’il faudrait publier pour répondre à cette question, nous avons fait le calcul à Paris.

**33 sur 310**. C’est le nombre d’unités légales déficitaires en 2022, 2023 et 2024 parmi celles dont les trois exercices figurent dans notre échantillon parisien. Pour la seule année 2024, **161 sur 525** sont en perte, soit **30,67 %**. Le dénominateur change parce que la première question exige trois bilans pour le même SIREN.

## Ce que permettent trois fichiers ouverts

Le [notebook](olap.ipynb) construit un cube OLAP dans DuckDB. On peut passer de la France à un arrondissement, isoler une activité et changer de poste comptable sans télécharger un nouveau fichier.

![Paris en 2024. La part des entreprises déficitaires passe de 35,51 % sous 500 000 euros de chiffre d’affaires à 12,50 % à partir de 50 millions. Le 8e arrondissement concentre 140 sièges.](paris-41-2024.png)

| Question · Paris, division 41, 2024 | Résultat dans l’échantillon |
|---|---:|
| Territoire · combien de sièges dans le 8ᵉ arrondissement ? | 140, dont 47 en perte |
| Activité · quel chiffre d’affaires pour la construction de bâtiments ? | 3 491,18 M€ |
| Taille · combien de pertes sous 500 000 € de chiffre d’affaires ? | 87 sur 245 |
| Dénomination · combien de sociétés commerciales à diffusion publique contiennent « CONSTRUCTION » dans leur nom ? | 14 SIREN distincts |
| Poste comptable · quel résultat d’exploitation médian pour ces 14 sociétés ? | 2 926 € |

Le texte du nom sert à rechercher une société. Le SIREN distingue les homonymes. La division **41** provient de la NAF rév. 2 française. Pour une comparaison avec l’ATECO italienne, il faut vérifier les versions des deux nomenclatures.

## Pourquoi Rome reste sans estimation

Le [registre italien](https://www.registroimprese.it/bilancio-d-esercizio/) permet d’obtenir le bilan d’une société. Pour refaire ce calcul à Rome, il faut pouvoir télécharger en bloc les comptes de plusieurs exercices avec un identifiant commun au registre. Nous n’avons pas trouvé ce fichier dans [l’offre italienne de données à forte valeur](https://hvdataset.infocamere.it/). Le [guide AgID de juillet 2026](<https://open.gov.it/sites/default/files/media/documents/2026-07/Vademecum%20sull%E2%80%99importanza%20dei%20dati%20di%20elevato%20valore%20in%20ottica%20di%20governo%20aperto%20-%20AgID%20%28%20Versione%201.4%29_1.pdf>), p. 16, signale l’indisponibilité des documents comptables sur ce canal.

La comparaison porte sur la possibilité de reproduire l’analyse. Elle ne permet pas de comparer la santé financière des deux capitales.

## Sources et versions

| Source ouverte | Contenu utilisé | Téléchargement |
|---|---|---|
| [Insee · Sirene](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret) · 1ᵉʳ décembre 2026 | Unités légales, SIREN, activité principale, dénomination et statut de diffusion | [Parquet · 722 Mo](https://static.data.gouv.fr/resources/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret/20261201-075253/stock-stockunitelegale-parquet.parquet) |
| [Insee · Sirene](https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret) · même date | Établissements, SIRET, SIREN, siège, commune et état administratif | [Parquet · 2,24 Go](https://static.data.gouv.fr/resources/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret/20261201-075748/stock-stocketablissement-parquet.parquet) |
| [Signaux Faibles · données INPI](https://www.data.gouv.fr/datasets/donnees-financieres-detaillees-des-entreprises-format-parquet) · 10 février 2026 | SIREN, clôture, type de bilan, confidentialité et postes de la liasse fiscale | [Parquet · 2,82 Go](https://static.data.gouv.fr/resources/donnees-financieres-detaillees-des-entreprises-format-parquet/20260210-082327/export-detail-bilan.parquet) |

Les fichiers relèvent de la [Licence Ouverte 2.0](https://github.com/etalab/licence-ouverte/blob/master/LO.md). Les calculs suivent le [dictionnaire BCE/INPI](<https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/ratios_inpi_bce>) des [ratios financiers](https://www.data.gouv.fr/datasets/ratios-financiers-bce-inpi).

Réutilisation indépendante des fichiers français identifiés dans le tableau, sans caution officielle. La licence autorise la copie, la transformation, la diffusion et l’usage commercial avec attribution et date de mise à jour. Le dépôt présente des résultats agrégés. Tout traitement de données personnelles doit respecter le RGPD et tenir compte du dernier statut de diffusion indiqué par l’Insee. [Eurostat](https://ec.europa.eu/eurostat/help/copyright-notice) applique ses propres conditions. La licence des données ne fixe pas celle du code : le code et les textes de ce dépôt sont sous [licence MIT](LICENSE).

## Reproduire et adapter

Avec Python 3.11, prévoir environ 5,8 Go de téléchargements, de l’espace pour la base et les fichiers temporaires. Depuis le répertoire du dépôt, dans un environnement virtuel actif, lancer les commandes suivantes.

```bash
python -m pip install jupyterlab duckdb==1.4.3 pandas==2.2.3 matplotlib==3.10.8 requests
jupyter lab olap.ipynb
```

Exécuter toutes les cellules. Le notebook vérifie les empreintes SHA256 et crée `data/france.duckdb`. Dans la section 4, remplacer `division="41"` par `division="62"` pour l’informatique. La section 7 accepte `ca`, `ebit` ou `resultat`. Les fichiers de données restent sur votre machine.

## Périmètre et limites

- **Sélection.** En 2024, 296 561 des 586 066 SIREN français présents dans les modèles individuels C et S sont retenus. Une seule ligne par SIREN et par an, diffusion publique, chiffre d’affaires positif, résultats net et d’exploitation disponibles. Les consolidés sont exclus.
- **Montants.** En C, chiffre d’affaires FL, résultat d’exploitation GG, résultat net HN ou DI si HN manque. Les divergences HN/DI sont exclues. En S, somme des cases 210, 214 et 218 si au moins une est renseignée, puis 270 et 310. Les montants sont ceux du Parquet, en euros courants.
- **Géographie.** Siège et activité au 30 novembre 2026, y compris pour les exercices antérieurs. On compte chaque SIREN une fois par exercice. Le siège ne localise pas les chantiers. Les chiffres décrivent les comptes retenus et ne s’extrapolent pas à toutes les entreprises.
