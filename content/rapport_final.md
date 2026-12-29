# Projet individuel de Géoinformatique II

## Analyse et prédiction de l'exposition au ruissellement de surface dans les communes valaisannes

## 1. Contexte, objectifs et hypothèses

Le ruissellement de surface se produit lorsque l'eau ne peut pas s'infiltrer suffisamment dans le sol et s'écoule en surface. Son importance dépend notamment des propriétés des sols, de la couverture végétale et des caractéristiques du territoire. Dans un canton montagneux comme le Valais, ces facteurs peuvent varier fortement d'une commune à l'autre.

L'objectif de ce projet est d'étudier les facteurs environnementaux associés à la proportion de surface communale exposée au ruissellement. L'analyse porte sur 122 communes valaisannes et combine des traitements géographiques dans QGIS avec une régression linéaire multiple en Python.

### Question de recherche

Dans quelle mesure les caractéristiques des sols, la couverture forestière et les densités des réseaux hydrographique et routier permettent-elles d'expliquer la proportion de surface communale exposée au ruissellement dans le canton du Valais ?

### Hypothèses

- **H1 :** Une teneur en argile élevée et une faible perméabilité des sols sont associées à une exposition plus importante au ruissellement.
- **H2 :** Les communes présentant une couverture forestière importante sont généralement moins exposées.
- **H3 :** La densité des réseaux hydrographique et routier contribue à expliquer les différences d'exposition entre communes.

La variable dépendante correspond au pourcentage de surface communale situé dans les zones d'aléa cartographiées par l'OFEV. Elle ne représente donc pas une probabilité d'inondation.

### Plan d'étude

L'analyse a été organisée en quatre étapes :

1. **Traitements spatiaux dans QGIS :** préparation des données d'origine, extraction des 122 communes valaisannes, calcul des surfaces exposées, des surfaces forestières, des densités hydrographique et routière, de la teneur moyenne en argile et de la perméabilité dominante.

2. **Construction de la table d'analyse :** regroupement des indicateurs par commune à l'aide de l'identifiant `BFS_NUMMER`, puis enregistrement dans un GeoPackage.

3. **Analyse statistique dans Python :** comparaison de 31 combinaisons de variables, sélection d'une régression linéaire multiple, évaluation sur un ensemble de test et calcul des intervalles de prédiction.

4. **Visualisation cartographique :** réalisation d'une carte des prédictions pour les 122 communes, accompagnée d'une analyse des performances et des incertitudes.

La carte finale présente les valeurs prédites à l'échelle communale. Une carte des résidus a été envisagée, mais n'a pas été retenue dans le rendu final.

## 2. Données et méthodologie

### 2.1 Géodonnées d'origine, incertitudes et sources

Cinq jeux de données ont été utilisés pour construire les variables de l'analyse.

| Données | Source et caractéristiques | Incertitude ou résolution | Téléchargement |
|---|---|---|---|
| Aléa de ruissellement | OFEV, polygones, File Geodatabase, EPSG:2056 | Incertitude quantitative : ---- | [OFEV](https://data.geo.admin.ch/browser/index.html#/collections/ch.bafu.gefaehrdungskarte-oberflaechenabfluss?.language=en) |
| Limites communales | swisstopo, swissBOUNDARIES3D, version 2026-01, EPSG:2056 | Précision géométrique ±0,5 m | [swissBOUNDARIES3D](https://ogd.swisstopo.admin.ch/ch.swisstopo.swissboundaries3d) |
| Forêts, rivières et routes | swisstopo, swissTLM3D, version 2026-02, EPSG:2056 | Limites forestières : 1–3 m | [swissTLM3D](https://ogd.swisstopo.admin.ch/ch.swisstopo.swisstlm3d) |
| Aptitude des sols | OFAG, Bodeneignungskarte, attribut WASSERDURC | Échelle 1:200 000 | [OFAG](https://data.geo.admin.ch/browser/index.html#/collections/ch.blw.bodeneignung-kulturland) |
| Teneur en argile | ISRIC, SoilGrids, raster GeoTIFF, EPSG:4326 | Pixels de 0,002262° × 0,002387° | [SoilGrids](https://soilgrids.org/) |

Les données ont été préparées principalement en EPSG:2056, afin d'effectuer les calculs de surfaces et de longueurs dans un système de coordonnées métrique.

Les données originales et les résultats intermédiaires ont été organisés séparément. Le raster SoilGrids a nécessité une préparation spécifique en raison de son système de coordonnées initial.

Les précisions indiquées dans le tableau caractérisent les données d'origine. Elles ne correspondent pas directement aux erreurs sur les indicateurs calculés.

### 2.2 Chaîne de prétraitement dans QGIS

Les traitements ont été réalisés dans QGIS à partir des données d'origine. Les résultats intermédiaires ont été utilisés pour construire une table contenant une observation par commune.

![Figure A1 - Chaîne de traitement du projet](img/diagram.png)

*Figure A1. Chaîne de traitement des données, des sources géographiques jusqu'aux prédictions et aux résultats cartographiques.*

**1. Préparation des limites communales**

La couche swissBOUNDARIES3D a servi de référence spatiale.

Les communes appartenant au canton du Valais ont été extraites afin de constituer la couche `communes_valais`.

Chaque commune est identifiée par le champ `BFS_NUMMER`, utilisé ensuite pour les jointures.

Le résultat contient 122 communes.

Le filtre attributaire exact utilisé pour sélectionner le canton reste à confirmer : ----.

**2. Calcul de la surface exposée au ruissellement**

La couche `Ruissellement_Valais` contient les polygones représentant les zones potentiellement exposées au ruissellement.

Les surfaces d'aléa situées dans chaque commune ont été calculées à partir des géométries communales et des polygones d'aléa.

Pour chaque commune, la surface exposée a été rapportée à la surface totale :

$$
Y_i = \frac{A_{\mathrm{exposée},i}}{A_{\mathrm{commune},i}}\times100
$$

avec :

- $Y_i$ : proportion de surface exposée de la commune $i$ (%).
- $A_{\mathrm{exposée},i}$ : surface exposée (m²).
- $A_{\mathrm{commune},i}$ : surface totale de la commune (m²).

La variable produite est `runoff_exposure_pct`.

Les résultats ont été calculés pour les 122 communes et sauvegardés. Ce traitement a nécessité plusieurs heures.

La méthode exacte de gestion des éventuels chevauchements entre polygones d'aléa reste à confirmer : ----.

**3. Calcul de la couverture forestière**

Les polygones forestiers de swissTLM3D ont été préparés pour la zone d'étude, puis intersectés avec les limites communales.

La couche intermédiaire `temp_forest_par_commune` représente les surfaces forestières associées aux communes.

Les surfaces ont ensuite été regroupées par commune dans `temp_stats_foret`.

La proportion forestière a été calculée selon :

$$
forest\_pct_i =
\frac{A_{\mathrm{forêt},i}}{A_{\mathrm{commune},i}}\times100
$$

Les surfaces sont exprimées en m² et le résultat en pourcentage.

La variable finale est `forest_pct`.

**4. Calcul de la densité du réseau hydrographique**

Les lignes du réseau hydrographique de swissTLM3D ont été découpées selon les limites communales.

La longueur totale des tronçons présents dans chaque commune a été calculée, puis rapportée à la superficie communale.

$$
river\_density_i =
\frac{L_{\mathrm{rivières},i}}{A_{\mathrm{commune},i}}
$$

avec :

- $L_{\mathrm{rivières},i}$ : longueur totale des rivières (km).
- $A_{\mathrm{commune},i}$ : superficie communale (km²).

La densité est exprimée en km/km².

Les statistiques intermédiaires sont enregistrées dans `temp_stats_rivieres`.

Les catégories exactes de cours d'eau retenues restent à vérifier : ----.

**5. Calcul de la densité routière**

Les routes et chemins de swissTLM3D ont été préparés dans la couche `temp_routes_valais`.

Les tronçons ont ensuite été découpés selon les limites communales dans `temp_routes_par_commune`.

Leurs longueurs ont été regroupées par commune dans `temp_stats_routes`.

La densité routière a été calculée selon :

$$
road\_density_i =
\frac{L_{\mathrm{routes},i}}{A_{\mathrm{commune},i}}
$$

avec les longueurs en km et les superficies en km².

La variable finale est `road_density`, exprimée en km/km².

La sélection exacte des catégories de routes et chemins reste à confirmer : ----.

**6. Calcul de la teneur moyenne en argile**

Le raster SoilGrids `out.tif`, initialement en EPSG:4326, a été préparé pour l'analyse spatiale.

La couche intermédiaire `temp_clay_valais_corrected` a été utilisée pour calculer des statistiques zonales sur les polygones communaux.

La statistique retenue est la moyenne des valeurs du raster dans chaque commune.

Le champ intermédiaire `_claymean` a servi à construire la variable finale `clay_pct_clay`, exprimée en pourcentage.

Les paramètres exacts de préparation du raster et la conversion des valeurs SoilGrids en pourcentage restent à confirmer : ----.

**7. Calcul de la perméabilité dominante**

La carte d'aptitude des sols de l'OFAG contient l'attribut `WASSERDURC`, représentant des classes de perméabilité.

Les classes utilisées sont 2, 3, 4, 5 et 6. La valeur −9999 représente une donnée manquante.

Les polygones ont été préparés dans `temp_permeabilite_valais`, puis intersectés avec les limites communales dans `temp_permeabilite_par_commune`.

Les surfaces occupées par chaque classe ont été regroupées dans `temp_stats_perm_classes`.

La classe dominante a été déterminée dans `temp_perm_dominante`, puis attribuée à chaque commune.

La variable finale est `perm_WASSERDURC`.

La règle exacte de traitement des valeurs manquantes et des éventuelles égalités entre classes reste à confirmer : ----.

**8. Construction de la table finale**

Les variables ont été regroupées par commune à l'aide du champ `BFS_NUMMER`.

La couche finale est `input_communes_modele_final`, enregistrée dans :

`resultats/projetindividuel_resultats.gpkg`

Elle contient :

- `runoff_exposure_pct` : exposition observée (%).
- `clay_pct_clay` : teneur moyenne en argile (%).
- `forest_pct` : couverture forestière (%).
- `river_density` : densité hydrographique (km/km²).
- `road_density` : densité routière (km/km²).
- `perm_WASSERDURC` : classe dominante de perméabilité.

Les 122 communes sont présentes et les variables utilisées dans le modèle ne contiennent aucune valeur manquante.

Le schéma de la chaîne de traitement est présenté en annexe (figure A1).

Les opérations détaillées sont documentées dans `METHODOLOGIE_REPRODUCTIBLE.md`. Les prétraitements QGIS ne sont pas considérés comme entièrement automatisés.

### 2.3 Modélisation statistique

La modélisation a été réalisée dans le notebook `notebook_maitre.ipynb`, avec Python 3.11.9 et scikit-learn.

Les données ont été séparées en deux ensembles :

- 97 communes d'entraînement.
- 25 communes de test.

La séparation utilise `random_state=42`.

Trente et une combinaisons de variables explicatives ont été comparées par validation croisée à cinq plis, en utilisant l'erreur absolue moyenne (MAE) comme critère de sélection.

Le modèle retenu est une régression linéaire multiple utilisant :

- `clay_pct_clay`.
- `forest_pct`.
- `perm_WASSERDURC`.

La perméabilité a été traitée comme une variable catégorielle avec `OneHotEncoder`, tandis que l'argile et la couverture forestière ont été conservées comme variables numériques.

Le modèle utilise `ColumnTransformer`, `Pipeline` et `LinearRegression`.

Le modèle final a été entraîné sur les 97 communes d'entraînement, puis évalué sur les 25 communes de test.

## 3. Résultats et incertitudes

### 3.1 Régression spatialisée et cartographie des prédictions

La validation croisée a conduit à sélectionner le modèle combinant argile, forêt et perméabilité, avec une MAE moyenne de **5,444 points de pourcentage**.

Les performances sur les 25 communes de test sont :

| Indicateur | Modèle final | Modèle de référence |
|---|---:|---:|
| MAE | 6,004 | 5,406 |
| RMSE | 7,756 | 6,748 |
| R² | −0,321 | ---- |

Le modèle de référence utilise la moyenne des valeurs d'entraînement.

Le R² négatif indique que les prédictions sont moins performantes, au sens de cet indicateur, qu'une prédiction constante fondée sur la moyenne des observations de test.

Le modèle final présente également une MAE et une RMSE supérieures à celles du modèle de référence utilisant la moyenne d'entraînement.

Les variables retenues ne suffisent donc pas à expliquer correctement les différences d'exposition entre communes.

Les prédictions ont néanmoins été conservées pour étudier leur répartition spatiale et leurs incertitudes.

Les valeurs prédites pour les 122 communes varient de **3,440 % à 44,304 %**.

La carte finale (figure 1) présente les prédictions à l'aide de cinq classes de quantiles, du jaune au rouge.
**Figure 1. Exposition au ruissellement de surface prédite dans les 122 communes valaisannes.**

[Voir la carte des prédictions (PDF)](img/Carte_predictions_ruissellement_Valais.pdf)


### 3.2 Analyse des résultats au regard des hypothèses

**H1 : Argile et perméabilité**

La teneur moyenne en argile et la perméabilité dominante sont retenues dans le modèle final. Ces variables font partie de la combinaison présentant la plus faible MAE parmi les modèles comparés.

Cependant, leur sélection ne permet pas de conclure que les communes riches en argile ou présentant une faible perméabilité sont nécessairement plus exposées.

Le sens des associations doit être vérifié à partir des coefficients estimés.

L'hypothèse H1 ne peut donc pas être considérée comme confirmée.

**H2 : Couverture forestière**

La couverture forestière est également retenue dans le modèle final.

Ce résultat indique qu'elle contribue à la combinaison sélectionnée, mais ne permet pas à lui seul de confirmer une relation négative entre couverture forestière et exposition au ruissellement.

Le coefficient de la variable doit être examiné pour vérifier le sens de cette relation.

L'hypothèse H2 reste donc non confirmée.

**H3 : Réseaux hydrographique et routier**

Les densités hydrographique et routière n'ont pas été retenues dans le modèle final.

Cela signifie qu'elles n'ont pas permis d'obtenir la meilleure MAE parmi les combinaisons comparées.

Cette exclusion ne démontre toutefois pas l'absence de relation entre les réseaux et l'exposition au ruissellement.

L'hypothèse H3 n'est donc pas confirmée par le modèle sélectionné.

Dans l'ensemble, la faible performance prédictive limite les conclusions pouvant être tirées sur les relations étudiées.

### 3.3 Incertitudes d'estimation

Les résidus ont été calculés sur les 25 communes de test :

$$
e_i = Y_{i,\mathrm{observé}} - Y_{i,\mathrm{prédit}}
$$

Le résidu moyen est de **+1,055 point de pourcentage**, avec un écart-type de **7,842 points**.

Des intervalles de prédiction conformes à 95 % ont été calculés à partir des erreurs absolues du jeu de test.

Pour 25 observations de calibration, le rang corrigé est :

$$
k = \lceil (25+1)\times0,95 \rceil = 25
$$

Le seuil corrigé obtenu est :

$$
q = 16,312160076064167
$$

Les intervalles bruts sont calculés selon :

$$
L_i = \hat{Y}_i-q
$$

$$
U_i = \hat{Y}_i+q
$$

Les bornes affichées ont ensuite été limitées à l'intervalle [0,100] %.

Les résultats sont les suivants :

| Indicateur | Valeur |
|---|---:|
| Seuil corrigé | 16,312 points |
| Largeur initiale | 32,624 points |
| Largeur moyenne après limitation | 31,659 points |
| Largeur minimale | 19,752 points |
| Largeur maximale | 32,624 points |
| Communes avec borne inférieure limitée à zéro | 32 |
| Réduction moyenne de largeur | 0,966 point |
| Réduction maximale de largeur | 12,872 points |

Les intervalles de prédiction ont été privilégiés aux intervalles de confiance sur les coefficients, car l'objectif est d'estimer l'incertitude associée à l'exposition prédite pour chaque commune.

Ces intervalles sont relativement larges, ce qui traduit une incertitude importante.

La méthode repose sur une hypothèse d'échangeabilité des observations. Les dépendances spatiales entre communes peuvent fragiliser cette hypothèse.

De plus, les intervalles ont été calibrés sur les communes de test, qui constituent également l'ensemble utilisé pour évaluer les performances du modèle. Ils ne constituent donc pas une validation indépendante supplémentaire.

### 3.4 Incertitudes de mesure

Les données géographiques présentent des niveaux de précision et de résolution différents.

| Source | Quantification | Effet possible |
|---|---|---|
| swissBOUNDARIES3D | ±0,5 m | Incertitude sur les limites et surfaces communales |
| swissTLM3D, forêts | 1–3 m | Incertitude sur les surfaces forestières |
| swissTLM3D, routes et objets bien définis | 0,2–1,5 m | Incertitude sur la position des objets linéaires |
| OFAG | Échelle 1:200 000 | Généralisation des propriétés des sols |
| SoilGrids | 0,002262° × 0,002387° | Résolution limitée des variations locales |
| OFEV | ---- | Incertitude sur la délimitation des zones d'aléa |

Les précisions géométriques peuvent influencer les surfaces et les longueurs calculées, particulièrement près des limites communales.

La carte de l'OFAG représente les propriétés des sols à une échelle relativement générale. La classe dominante attribuée à une commune ne permet donc pas de représenter toutes les variations locales.

De même, la résolution de SoilGrids limite la représentation des différences de teneur en argile à petite échelle.

Ces valeurs caractérisent les données d'origine, mais ne représentent pas une propagation quantitative complète des erreurs jusqu'aux prédictions.

L'incertitude quantitative propre à la carte d'aléa de l'OFEV reste à documenter : ----.

### 3.5 Incertitudes de visualisation

La carte des prédictions utilise cinq classes de quantiles.

| Classe | Intervalle (%) | Largeur (points) |
|---|---|---:|
| 1 | 3,4–15,3 | 11,9 |
| 2 | 15,3–18,0 | 2,7 |
| 3 | 18,0–20,8 | 2,8 |
| 4 | 20,8–24,6 | 3,8 |
| 5 | 24,6–44,3 | 19,7 |

La largeur minimale est de **2,7 points**, la maximale de **19,7 points** et la moyenne de **8,18 points de pourcentage**.

Les classes centrales couvrent des intervalles relativement étroits, tandis que les classes extrêmes regroupent des valeurs plus dispersées.

Cette classification facilite la comparaison visuelle entre communes, mais masque les variations à l'intérieur d'une même classe.

L'agrégation communale constitue une autre limite : une commune présentant une faible proportion exposée peut néanmoins contenir des zones localement sensibles.

### 3.6 Limites et discussion

La principale limite du modèle est sa faible performance prédictive sur les communes de test.

Le ruissellement dépend également de facteurs comme la topographie, les précipitations et certaines caractéristiques locales qui ne sont pas directement représentés dans le modèle.

L'utilisation de valeurs moyennes ou dominantes à l'échelle communale peut également masquer une partie de cette variabilité.

Les résultats doivent donc être considérés comme une analyse exploratoire des relations entre facteurs environnementaux et exposition cartographiée, plutôt que comme des prévisions fiables à l'échelle locale.

## 4. Reproductibilité, métadonnées FAIR et rendu final

### 4.1 Architecture du projet

Le projet est organisé dans une archive contenant les principaux fichiers nécessaires à la consultation des résultats et à la reproduction de l'analyse statistique.

Structure prévue :

- `projetindividuel.qgz` : projet QGIS et mise en page cartographique.
- `notebook_maitre.ipynb` : analyse statistique et calcul des incertitudes.
- `requirements.txt` : dépendances Python.
- `README.md` : documentation générale.
- `METHODOLOGIE_REPRODUCTIBLE.md` : description détaillée des traitements.
- `communes_runoff_results.xlsx` : résultats des calculs communaux.
- `resultats/projetindividuel_resultats.gpkg` : données spatiales préparées.
- `resultats/predictions_ruissellement.csv` : prédictions.
- `resultats/predictions_intervalles_ruissellement.csv` : prédictions et intervalles.
- `z rendu final/Carte_predictions_ruissellement_Valais.pdf` : carte finale.
- `z rendu final/Figure_A1_chaine_traitement.png` : schéma de traitement.

Les données d'origine volumineuses ne sont pas toutes incluses dans l'archive. Elles restent accessibles depuis les liens publics indiqués dans la méthodologie.

Le notebook utilise un chemin relatif pour charger le GeoPackage principal.

L'exécution complète du notebook n'a pas encore été vérifiée. Les prétraitements QGIS ne sont pas entièrement automatisés.

La reproductibilité complète du projet reste donc à confirmer.

### 4.2 Métadonnées et principes FAIR

Les métadonnées doivent permettre d'identifier les sources, les versions, les systèmes de coordonnées, les unités, les méthodes de traitement et les limites des données.

Les principes FAIR sont pris en compte de la manière suivante :

**Findable et les couches possèdent des noms explicites. Les sources des données et les principales variables sont documentées.

Les métadonnées doivent préciser le titre, la description, les mots-clés, l'emprise géographique, les dates et les fournisseurs.

**Accessible**

Les données d'origine sont accessibles depuis les portails publics des fournisseurs.

Le projet final sera distribué sous forme d'une archive ZIP de moins de 2 Go.

Lien de téléchargement : ----.

**Interoperable**

Les résultats sont enregistrés dans des formats courants :

- GeoPackage pour les données spatiales vectorielles.
- GeoTIFF pour les rasters.
- CSV pour les tableaux.
- Jupyter Notebook pour l'analyse Python.

Les systèmes de coordonnées et les unités sont documentés.

**Reusable**

Le notebook, les paramètres de modélisation, les résultats et le schéma de traitement sont conservés.

Les licences des données doivent être vérifiées et renseignées dans les métadonnées : ----.

Les opérations QGIS sont décrites dans `METHODOLOGIE_REPRODUCTIBLE.md`, mais leur automatisation complète n'est pas confirmée.

### 4.3 Rendu final

Le rendu comprend :

- Le rapport final.
- La carte des prédictions (figure 1).
- Le schéma de traitement (figure A1).
- Le notebook Python.
- Le projet QGIS.
- Les données préparées et les tableaux de résultats.
- La documentation de reproductibilité.
- L'archive ZIP de moins de 2 Go.

Nom et taille de l'archive : ----.

Lien de téléchargement : ----.

Adresse du site web du projet : ----.

L'adresse du site sera déposée sur Moodle pour le rendu final.

## Figures

**Figure 1.** Exposition au ruissellement de surface prédite dans les 122 communes valaisannes. Régression linéaire multiple et représentation en cinq classes de quantiles.


## Annexe

**Figure A1.** Chaîne de traitement des données, depuis les sources géographiques jusqu'à la modélisation Python et aux résultats cartographiques.


