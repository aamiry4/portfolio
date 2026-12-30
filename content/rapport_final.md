# Projet individuel de Géoinformatique II
# Analyse du ruissellement de surface dans les communes valaisannes

*April Amiry — Géoinformatique II, Université de Lausanne — décembre 2026*

## 1. Contexte, objectifs et hypothèses

En Valais, le relief et la diversité des sols et de leur couverture rendent l'étude du ruissellement de surface particulièrement intéressante. Ce projet examine les différences d'exposition cartographiée entre communes.

**Question de recherche :** dans quelle mesure les caractéristiques des sols, la couverture forestière et les densités hydrographique et routière permettent-elles d'expliquer la proportion de surface communale exposée au ruissellement en Valais ?

Sur les 122 communes valaisannes étudiées, j'examine trois hypothèses : (H1) forte teneur en argile et faible perméabilité associées à une exposition plus importante ; (H2) couverture forestière associée à une exposition plus faible ; (H3) association avec la densité hydrographique. La densité routière est exploratoire. Y représente la proportion de surface couverte par la carte d'aléa de l'OFEV, non une probabilité d'inondation.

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

En MN95 (EPSG:2056), Python intersecte les polygones d'aléa par lots de 500 avec les communes. Y = 100 × surface exposée / surface communale. Les X sont la teneur moyenne en argile (%), la couverture forestière (%), les densités hydrographique et routière (km/km²) et la classe dominante de perméabilité (*WASSERDURC*, classes 2–6).

Le schéma A1 détaille les découpages, intersections, calculs géométriques, statistiques par catégories et zonales, puis jointures par BFS_NUMMER. Python reproduit ces traitements depuis les extraits régionaux, la carte OFAG et le raster brut (grille QGIS archivée). Les 122 observations sont complètes. La reconstruction correspond au tableau original, sauf un écart de 0,0036 pp pour l'argile d'une commune lié à deux pixels du masque. Le tableau original reste la référence du modèle.

Une régression linéaire multiple est adaptée à Y, quantitative continue. Les 31 combinaisons des cinq X sont comparées par MAE en validation croisée à cinq plis sur les 97 communes d'apprentissage uniquement. Le modèle retenu combine argile, forêt et perméabilité (catégorielle) ; 25 communes sont réservées au test (graine 42).

## 3. Résultats et incertitudes

L'analyse exploratoire montre une association négative entre l'exposition et la couverture forestière (Spearman : −0,375), compatible avec H2, ainsi qu'avec la teneur en argile (−0,396), contrairement à l'attente de H1. L'association avec la densité hydrographique est faible (−0,145) ; H3 est peu soutenue. La classe de perméabilité ne doit pas être interprétée comme une mesure continue. Ces associations ne démontrent pas de causalité.

La MAE de validation croisée du modèle retenu vaut 5,444 points de pourcentage (pp). Sur les communes de test, ses performances sont les suivantes :

| Modèle | MAE (pp) | RMSE (pp) | R² |
|---|---:|---:|---:|
| Régression multiple | 6,004 | 7,756 | −0,321 |
| Moyenne d'apprentissage | 5,406 | 6,748 | — |

La régression est moins performante que la référence. Les prédictions varient de 3,4 à 44,3 %, avec des valeurs fortes dans plusieurs communes du sud et du centre-est (figure 1). Les résidus du test montrent des sous-estimations à l'ouest et des surestimations au centre (figure 2), sans démontrer une autocorrélation.

**Incertitude de mesure.** Des buffers de ±0,5 m sur les limites communales, à surface exposée fixe, donnent une variation médiane de Y de 0,0095 pp et maximale de 0,063 pp. Ce scénario ne propage pas l'erreur du numérateur. Les pixels d'argile reprojetés (219,41 × 219,43 m) n'améliorent pas la précision source. Les autres précisions/résolutions figurent dans le tableau ; les erreurs propres à l'aléa et à la teneur en argile ne sont pas quantifiées.

**Incertitude d'estimation.** Pour estimer l'incertitude d'une commune individuelle, les intervalles de prédiction nominaux à 95 % utilisent le quantile de Student, le levier et la variance résiduelle d'apprentissage (91 degrés de liberté, écart-type 7,218 pp). Les bornes sont limitées à [0, 100] % : largeur moyenne 28,895 pp (19,416–35,169 pp), 20 bornes inférieures ramenées à zéro. Le test couvre 23/25 communes (92 %). Ces intervalles larges reposent sur les hypothèses classiques de régression, notamment l'indépendance des erreurs.

**Incertitude de visualisation.** Les cinq classes de quantiles ont des amplitudes de 2,7 à 19,7 pp (écart théorique maximal au milieu de classe : 9,85 pp). L'écart réel au milieu de classe atteint en moyenne 2,477 pp et au maximum 9,842 pp. L'agrégation communale masque la variabilité locale.

Les résultats restent exploratoires : absence de variables topographiques et pluviométriques, dépendance spatiale possible, aléa lui-même modélisé. La somme des surfaces intersectées sans union globale peut compter des recouvrements. La carte prédite ne remplace pas la carte officielle.

## 4. Reproductibilité, données et métadonnées

Le projet contient le GeoPackage et ses groupes QGIS source, temp, input et results, les FileGDB, rasters, notebook, code et schéma A1. Les extraits régionaux swissTLM3D remplacent les données nationales volumineuses. Le README et requirements.txt documentent l'exécution (Python 3.11.9, chemins relatifs, graine fixe) ; le calcul de Y est relançable en option.

Les 37 couches QGIS sont documentées (38 couches et tables inventoriées) ; les deux CSV de métadonnées précisent provenance, SCR, licences, dates, traitements et liens publics, conformément aux objectifs FAIR.

**[Télécharger le projet empaqueté (ZIP, OneDrive)](**[Télécharger le projet complet (ZIP, 1,948 Go)](https://1drv.ms/u/c/64a6371876ef339c/IQDOLrra8oe1Tqox5vegdh_gAT3Sm2BwhpgW89wWJfxmCzQ)**)**

---

## Figures

![Carte de l'exposition au ruissellement prédite dans les communes valaisannes](img/Carte_predictions_ruissellement_Valais.png)

*Figure 1 — Exposition prédite pour les 122 communes, selon la régression ajustée sur les 97 communes d'apprentissage. Classes de quantiles. Réalisation : April Amiry, QGIS.*

![Distribution spatiale des résidus dans les 25 communes de test](img/Carte_residus_ruissellement_Valais.png)

*Figure 2 — Résidus sur le test (valeur cartographiée moins prédiction) : positif = sous-estimation, négatif = surestimation. Communes d'apprentissage en gris. Réalisation : April Amiry, Python.*

## Annexe A1 — Chaîne des prétraitements et de modélisation

![Schéma de la chaîne complète des prétraitements et de la modélisation](img/a1_final.png)

*Annexe A1 — Traitements QGIS initiaux et reconstruction automatisée en Python. Voir le notebook maître et le script de prétraitement inclus dans le projet.*
