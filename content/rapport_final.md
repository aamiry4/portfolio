# Analyse du ruissellement de surface dans les communes valaisannes

*April Amiry — Géoinformatique II, Université de Lausanne — décembre 2026 — révision du 31.12.2026*

## 1. Contexte, objectifs et hypothèses

En Valais, le relief et la diversité des sols et de leur couverture rendent l'étude du ruissellement de surface particulièrement intéressante. Ce projet examine les différences d'exposition cartographiée entre communes.

**Question de recherche :** dans quelle mesure les caractéristiques des sols, la couverture forestière et les densités hydrographique et routière permettent-elles d'expliquer la proportion de surface communale exposée au ruissellement en Valais ?

Sur les 122 communes valaisannes étudiées, j'examine trois hypothèses : (H1) forte teneur en argile et faible perméabilité associées à une exposition plus importante ; (H2) couverture forestière associée à une exposition plus faible ; (H3) association avec la densité hydrographique. La densité routière est exploratoire. Y représente la proportion de surface communale couverte par les classes de profondeur de la carte d'aléa de l'OFEV, non une probabilité d'inondation.

## 2. Données et méthodologie

### Géodonnées

| Donnée, fournisseur et accès public | Type, SCR d'origine et précision / résolution | Téléchargement et rôle |
|---|---|---|
| [Carte de l'aléa ruissellement](https://www.bafu.admin.ch/fr/ruissellement), OFEV / AECA / ASA | Polygones, FileGDB, MN95 ; aléa modélisé, précision propre non établie | 27.12.2026 ; Y |
| [swissBOUNDARIES3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d), swisstopo, 01.2026 | Polygones 3D, MN95/LN02 ; ±0,5 m horizontal | 14.12.2026 ; communes et surfaces de référence |
| [swissTLM3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d), swisstopo, 02.2026 | Forêts (polygones), rivières, routes et chemins (lignes) ; MN95/LN02 ; 1–3 m pour objets mal délimités, 0,2–1,5 m pour objets bien définis ; précision hydrographique spécifique non établie | 14.12.2026 ; trois variables X |
| [Carte des aptitudes des sols](https://www.blw.admin.ch/fr/carte-des-aptitudes-des-sols), OFAG | Polygones, FileGDB, MN95 ; échelle 1:200 000 | 24.12.2026 ; perméabilité X |
| [SoilGrids – argile](https://maps.isric.org/generated/soilgrids/clay.html), ISRIC | GeoTIFF, EPSG:4326 ; résolution nominale 250 m ; profondeur d'origine non confirmée | 24.12.2026 ; argile X |

Réutilisation avec attribution : [OGD swisstopo](https://www.swisstopo.admin.ch/fr/conditions-utilisation-geodonnees-et-geoservices-gratuit), conditions OFEV et OFAG, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) pour SoilGrids ; détails dans les métadonnées.

### Prétraitement et modélisation

En MN95 (EPSG:2056), Python intersecte les polygones d'aléa avec les communes. La révision exclut les codes 88 et 99 (glaciers et eaux) et conserve les classes de profondeur 0, 0,1 et 0,25 du [rapport technique OFEV, annexe F, tableau 16](https://www.bafu.admin.ch/dam/fr/sd-web/DEm7R2xCdfPk/gefaehrdungskarte-oberflaechenabfluss-schweiz-technischer-bericht.pdf#page=61). Y = 100 × surface exposée / surface communale entière. Trois contrôles directs concordent avec la soustraction du cache initial. La surface retenue passe de 1 342,69 à 669,25 km² et l'exposition communale moyenne de 20,33 à 14,02 %. Les X sont la teneur moyenne en argile (%), la couverture forestière (%), les densités hydrographique et routière (km/km²) et la classe dominante de perméabilité (*WASSERDURC*, classes 2–6).

Le schéma A1 détaille les découpages, intersections, calculs géométriques, statistiques par catégories et zonales, puis jointures par BFS_NUMMER. Python reproduit ces traitements depuis les extraits régionaux, la carte OFAG et le raster brut (grille QGIS archivée). Les 122 observations sont complètes. Les X sont inchangés et reconstruits à la précision numérique près, sauf un écart de 0,0036 pp d'argile lié à deux pixels du masque. Le tableau QGIS corrigé reste la référence.

La régression linéaire multiple est choisie pour son interprétabilité et l'effectif limité. Les 31 combinaisons des cinq X sont comparées par MAE en validation croisée à cinq plis sur les 97 communes d'apprentissage. Une forêt aléatoire (300 arbres, profondeur 4, minimum 4 observations/feuille) est comparée sur les mêmes plis. Le modèle retenu combine argile, rivières, routes et perméabilité codée par indicatrices ; 25 communes sont mises à part (graine 42). La partition initiale est conservée : elle n'est pas une nouvelle validation externe.

## 3. Résultats et incertitudes

**Conclusion sur les hypothèses.** 

| Hypothèse | Résultat et interprétation |
|---|---|
| H1 : argile et faible perméabilité | Spearman argile +0,345, conforme à l'attente ; association avec le code de perméabilité faible (−0,107). H1 partiellement soutenue. |
| H2 : effet protecteur de la forêt | Spearman +0,390, contraire à l'attente d'une association négative. La forêt n'est pas retenue par validation croisée. |
| H3 : hydrographie | Spearman −0,002, pratiquement nul. Les routes, exploratoires, présentent une association positive plus marquée (+0,480). |

| Modèle | MAE CV (pp) | MAE test (pp) | RMSE test (pp) | R² test |
|---|---:|---:|---:|---:|
| Régression multiple | 2,263 | 2,108 | 2,765 | 0,249 |
| Random Forest | 2,396 | 2,182 | 3,093 | 0,060 |
| Moyenne d'apprentissage | — | 2,531 | 3,196 | −0,004 |

La régression présente la meilleure MAE en validation croisée et dépasse la référence sur le test. Son R² d'apprentissage est de 0,413 et son R² ajusté de 0,374. Elle explique donc une partie des écarts entre communes, mais son pouvoir prédictif reste modéré. Les prédictions vont de 7,39 à 23,25 %. La comparaison spatiale des observations et prédictions (figure 3) permet d'examiner les écarts sur les deux échantillons.

La carte des résidus (figure 2) identifie les erreurs les plus fortes, notamment Collombey-Muraz (+7,408 pp : sous-estimation) et Vionnaz (−6,499 pp : surestimation). Le relief et les caractéristiques locales de l'occupation du sol pourraient contribuer aux écarts, sans que le modèle permette de le démontrer. La distance de Cook signale quatre communes d'apprentissage au seuil exploratoire 4/97 (0,0412) ; elles sont conservées, car leur influence n'implique pas une erreur de donnée.

**Incertitude de mesure.** Des buffers de ±0,5 m sur les limites communales, à surface exposée fixe, donnent une variation médiane de Y de 0,0076 pp et maximale de 0,0468 pp. Ce scénario ne propage pas l'erreur du numérateur. Les pixels d'argile reprojetés (219,41 × 219,43 m) n'améliorent pas la précision source. Les autres précisions/résolutions figurent dans le tableau ; les erreurs propres à l'aléa et à la teneur en argile ne sont pas quantifiées.

**Incertitude d'estimation.** Pour estimer l'incertitude d'une commune individuelle, les intervalles de prédiction nominaux à 95 % utilisent le quantile de Student, le levier et la variance résiduelle d'apprentissage (90 degrés de liberté, écart-type 2,923 pp). Les bornes sont limitées à [0, 100] % : largeur moyenne 12,024 pp (11,727–14,490 pp), aucune borne inférieure tronquée. Le test couvre 24/25 communes (96 %). Ces intervalles larges reposent sur les hypothèses classiques de régression, notamment l'indépendance des erreurs.

**Incertitude de visualisation.** Les cinq classes de quantiles ont une amplitude maximale de 7,641 pp (demi-amplitude : 3,820 pp). L'écart réel au milieu de classe atteint en moyenne 1,098 pp et au maximum 3,820 pp. L'agrégation communale masque la variabilité locale.

Les résultats restent exploratoires : absence de relief et de précipitations parmi les X, profondeur SoilGrids non confirmée, dépendance spatiale possible, aléa lui-même modélisé. Les associations ne démontrent pas de causalité. La somme des surfaces intersectées sans union globale peut compter des recouvrements. La carte prédite ne remplace pas la carte officielle.

## 4. Reproductibilité, données et métadonnées

Le projet contient le GeoPackage et ses groupes QGIS source, temp, input et results, les FileGDB, rasters, notebook, code et schéma A1. Les extraits régionaux swissTLM3D remplacent les données nationales volumineuses. Le README et requirements.txt documentent l'exécution (Python 3.11.9, chemins relatifs, graine fixe) ; le calcul de Y est relançable en option. L'audit conserve le cache initial et les surfaces exclues.

Les 37 couches QGIS sont documentées (38 couches et tables inventoriées) ; les deux CSV de métadonnées précisent provenance, SCR, licences, dates, traitements et liens publics, conformément aux objectifs FAIR.

**[Télécharger le projet empaqueté (ZIP, OneDrive)](https://1drv.ms/u/c/64a6371876ef339c/IQDSImyC9_V6Q5MI3qH8kE_bAbQVyoYXSRbt7y35D4Z7sgQ?e=6oaag5)**

---

## Figures

![Carte de l'exposition au ruissellement prédite dans les communes valaisannes](img/Carte_predictions_ruissellement_Valais.png)

*Figure 1 — Exposition prédite pour les 122 communes, selon la régression ajustée sur les 97 communes d'apprentissage. Classes de quantiles. Réalisation : April Amiry, Python ; classes identiques au projet QGIS.*

![Distribution spatiale des résidus dans les 25 communes de test](img/Carte_residus_ruissellement_Valais.png)

*Figure 2 — Résidus sur le test (valeur cartographiée moins prédiction) : positif = sous-estimation, négatif = surestimation. Communes d'apprentissage en gris. Réalisation : April Amiry, Python.*

![Comparaison des expositions cartographiées et prédites par échantillon](img/Carte_comparaison_ruissellement_Valais.png)

*Figure 3 — Observations et prédictions, apprentissage et test présentés séparément avec une échelle commune.*

## Annexe A1 — Chaîne des prétraitements et de modélisation

![Schéma de la chaîne complète des prétraitements et de la modélisation](img/a1_final.png)

*Annexe A1 — Traitements QGIS initiaux et reconstruction automatisée en Python. Voir le notebook maître et le script de prétraitement inclus dans le projet.*
