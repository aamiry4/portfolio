# Rapport final

# Analyse des facteurs influençant l'exposition au ruissellement de surface dans les communes valaisannes

## 1. Contexte et objectifs

Le ruissellement de surface se produit lorsque l'eau de pluie ne s'infiltre pas suffisamment dans le sol et s'écoule à sa surface. Ce phénomène peut provoquer des inondations lors de fortes précipitations. En Valais, le relief montagneux, les propriétés des sols et l'occupation du territoire peuvent influencer la répartition des zones exposées.

Ce projet vise à étudier les différences d'exposition au ruissellement entre les communes valaisannes et à déterminer dans quelle mesure certaines caractéristiques du territoire permettent de les expliquer.

**Question de recherche :**

Dans quelle mesure les caractéristiques des sols, la couverture forestière et le réseau hydrographique permettent-ils d'expliquer la proportion de surface exposée au ruissellement dans les communes valaisannes ?

**Hypothèses :**

- **H1 :** Les communes présentant des sols moins perméables et une teneur en argile plus élevée ont une proportion de surface exposée au ruissellement plus importante.
- **H2 :** Une couverture forestière plus importante est associée à une exposition plus faible au ruissellement.
- **H3 :** La densité du réseau hydrographique est associée à des différences d'exposition au ruissellement entre les communes.

L'analyse repose sur une comparaison des caractéristiques environnementales des communes et sur un modèle de régression permettant d'estimer leur exposition au ruissellement.

Les résultats seront présentés sous forme de cartes communales, notamment une carte des valeurs prédites par le modèle, accompagnée de graphiques statistiques.

## 2. Méthodologie

### Données utilisées

L'étude repose sur six catégories de données provenant de cinq jeux de données principaux. Les limites administratives sont issues de swissBOUNDARIES3D, tandis que les surfaces forestières et le réseau hydrographique proviennent de swissTLM3D. Les caractéristiques des sols sont représentées par la carte d'aptitude des sols de l'OFAG et les données SoilGrids sur la teneur en argile. La carte de l'aléa ruissellement de l'OFEV permet de définir les surfaces potentiellement exposées.

| Données | Nom de la couche | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l'analyse |
|---|---|---|---|---|---|---|---|---|
| Carte de l'aléa ruissellement | `Ruissellement_Valais` (`Gefaehrdungskarte_Oberflaechenabfluss_VS.gdb`) | Office fédéral de l'environnement (OFEV) | Vecteur (polygones), File Geodatabase | [OFEV](https://www.bafu.admin.ch/) | 27 décembre 2026 | EPSG:2056 (LV95) | ---- | Variable dépendante (Y) : proportion de surface communale exposée au ruissellement |
| Carte d'aptitude des sols | `Bodeneignungskarte_LV95.gdb` | Office fédéral de l'agriculture (OFAG) | Vecteur (polygones), File Geodatabase | [OFAG](https://www.blw.admin.ch/de/bodeneignungskarte) | 24 décembre 2026 | EPSG:2056 (LV95) | Échelle 1:200 000 | Perméabilité des sols (`WASSERDURC`), utilisée pour créer `temp_permeabilite_valais` |
| Limites administratives suisses | `swissboundaries3d_2026-01_2056_5728.gdb` (`communes_valais`) | swisstopo | Vecteur (polygones 3D), File Geodatabase | [swisstopo](https://www.swisstopo.admin.ch/) | 14 décembre 2026 | EPSG:2056 (LV95), EPSG:5728 (LN02) | Précision géométrique : ± 0,5 m | Délimitation des 122 communes valaisannes et calcul des statistiques communales |
| Couverture forestière | swissTLM3D → `temp_forest_valais` | swisstopo | Vecteur (polygones), GeoPackage | [swisstopo](https://www.swisstopo.admin.ch/) | 14 décembre 2026 | EPSG:2056 (LV95), LN02 | Précision géométrique : 1 à 3 m | Variable explicative (X) : proportion de surface forestière par commune |
| Réseau hydrographique | swissTLM3D → `temp_rivieres_valais` | swisstopo | Vecteur (géométrie à confirmer), GeoPackage | [swisstopo](https://www.swisstopo.admin.ch/) | 14 décembre 2026 | EPSG:2056 (LV95), LN02 | ---- | Variable explicative (X) : caractérisation du réseau hydrographique par commune |
| Teneur en argile des sols | `out.tif` | ISRIC – SoilGrids | Raster (GeoTIFF) | [SoilGrids](https://soilgrids.org/) | 24 décembre 2026 | EPSG:4326 (WGS 84) | 0,002262° × 0,002387° par pixel | Variable explicative (X) : teneur moyenne en argile par commune (`claymean`, en %) |

Les données vectorielles suisses sont utilisées dans le système de coordonnées CH1903+ / LV95 (EPSG:2056). Le raster SoilGrids d'origine est en WGS 84 (EPSG:4326).

Les précisions géométriques indiquées correspondent aux spécifications des jeux de données. Elles ne représentent pas directement l'incertitude des indicateurs calculés à l'échelle communale.

### Chaîne de prétraitement

Les traitements spatiaux sont réalisés dans QGIS afin de produire des indicateurs comparables à l'échelle des communes valaisannes.

**Délimitation de la zone d'étude**

Les limites administratives de swissBOUNDARIES3D sont utilisées pour extraire les communes du canton du Valais. La couche `communes_valais` contient 122 entités et sert de référence spatiale aux calculs.

**Préparation des variables explicatives**

Les surfaces forestières et le réseau hydrographique sont extraits de swissTLM3D puis découpés selon l'emprise du Valais. Les couches intermédiaires comprennent notamment `temp_forest_valais`, `temp_forest_par_commune`, `temp_rivieres_valais` et `temp_rivieres_par_commune`.

La carte d'aptitude des sols est utilisée pour préparer la couche `temp_permeabilite_valais`, qui contient notamment l'attribut `WASSERDURC`, relatif à la perméabilité des sols.

La teneur en argile provient du raster SoilGrids `out.tif`. Après correction des valeurs et de la gestion des données manquantes, les valeurs moyennes sont calculées à l'échelle communale. La variable `claymean` est exprimée en pourcentage.

**Préparation de la variable dépendante**

La carte de l'aléa ruissellement est disponible sous forme de polygones dans la couche `Ruissellement_Valais`.

La proportion de surface exposée doit être calculée pour chaque commune selon la formule :

$$
Y_i = \frac{A_{\text{exposée},i}}{A_{\text{commune},i}} \times 100
$$

où :

- $Y_i$ représente la proportion de surface exposée de la commune $i$, en % ;
- $A_{\text{exposée},i}$ représente la surface exposée au ruissellement, en m² ;
- $A_{\text{commune},i}$ représente la surface totale de la commune, en m².

**Traitements restant à documenter :** ----

Le schéma de la chaîne de prétraitement sera présenté en annexe.

### Modélisation statistique

L'analyse prévoit l'ajustement d'un modèle de régression reliant la proportion de surface exposée au ruissellement aux variables environnementales retenues.

Le modèle envisagé est une régression linéaire multiple :

$$
Y_i = \beta_0 + \beta_1 X_{1i} + \beta_2 X_{2i} + \cdots + \varepsilon_i
$$

où $Y_i$ représente l'exposition au ruissellement, les $X$ correspondent aux variables explicatives et $\varepsilon_i$ représente l'erreur résiduelle.

Les variables effectivement retenues, les paramètres du modèle et la méthode de validation seront précisés après l'analyse.

**Variables finales :** ----

**Méthode de validation :** ----

## 3. Résultats

### Analyse spatiale

La répartition de l'exposition au ruissellement dans les communes valaisannes est présentée sur une carte thématique.

**Figure 1 : Carte de la proportion de surface communale exposée au ruissellement.**

----

Les relations entre les variables explicatives et l'exposition au ruissellement sont examinées à l'aide de statistiques descriptives et de graphiques.

**Résultats de l'analyse exploratoire :** ----

### Régression spatialisée

Le modèle de régression est utilisé pour estimer la proportion de surface exposée au ruissellement dans chaque commune.

Les prédictions sont représentées spatialement afin de comparer les différences d'exposition estimées sur l'ensemble du territoire étudié.

**Figure 2 : Carte des prédictions du modèle de régression.**

----

Les performances du modèle sont évaluées à l'aide d'indicateurs statistiques adaptés.

- Coefficient de détermination $R^2$ : ----
- Erreur quadratique moyenne (RMSE) : ----
- Erreur absolue moyenne (MAE) : ----

### Incertitudes

L'incertitude liée au modèle sera quantifiée à l'aide d'intervalles de confiance ou de prédiction à 95 e et justification :** ----

**Résultats des intervalles :** ----

Les incertitudes seront également examinées à trois niveaux :

- **Mesure :** précision et limites des géodonnées d'origine.
- **Estimation :** erreurs du modèle et incertitude des prédictions.
- **Visualisation :** effets de l'agrégation communale et des choix de représentation cartographique.

**Quantification des incertitudes :** ----

### Discussion

Les résultats seront confrontés aux hypothèses initiales afin d'identifier les variables les plus associées à l'exposition au ruissellement.

**Interprétation des résultats :** ----

**Limites méthodologiques :** ----

## 4. Données et métadonnées

Les données et les résultats du projet sont organisés dans des dossiers séparant les données d'origine, les traitements intermédiaires et les résultats finaux.

Les couches produites dans QGIS sont enregistrées dans le GeoPackage `projetindividuel_resultats.gpkg`.

Pour faciliter la réutilisation du projet, les données seront accompagnées de leurs métadonnées : source, système de coordonnées, description des attributs, unités et traitements réalisés.

Le projet final sera empaqueté dans une archive de moins de 2 Go et mis à disposition au moyen d'un lien de téléchargement. L'organisation des fichiers et la documentation devront permettre de retrouver, comprendre et réutiliser les données conformément aux principes FAIR.

**Lien de téléchargement du projet :** ----

**Vérification des métadonnées :** ----

**Vérification de la taille de l'archive :** ----


