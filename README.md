# Les comptes des entreprises françaises

**Français** · [Italiano](README.it.md) · [Ouvrir le notebook](olap.ipynb)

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

Les fichiers relèvent de la [Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Les calculs suivent le [dictionnaire BCE/INPI](<https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/ratios_inpi_bce>) des [ratios financiers](https://www.data.gouv.fr/datasets/ratios-financiers-bce-inpi).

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
- **Géographie.** Siège et activité au 1ᵉʳ décembre 2026, y compris pour les exercices antérieurs. On compte chaque SIREN une fois par exercice. Le siège ne localise pas les chantiers. Les chiffres décrivent les comptes retenus et ne s’extrapolent pas à toutes les entreprises.
