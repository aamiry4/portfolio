# Projet individuel de Géoinformatique II

## Analyse et prédiction de l'exposition au ruissellement de surface dans les communes valaisannes

## 1. Contexte, objectifs et hypothèses

Le ruissellement de surface se produit lorsque l'eau ne s'infiltre pas suffisamment dans le sol et s'écoule en surface. Son importance dépend notamment des propriétés des sols, de la végétation et des caractéristiques du territoire.

Ce projet étudie les facteurs environnementaux associés à l'exposition au ruissellement dans 122 communes du canton du Valais. Il combine des traitements spatiaux dans QGIS et une régression linéaire multiple en Python.

La question de recherche est la suivante : *dans quelle mesure les caractéristiques des sols, la couverture forestière et les réseaux hydrographique et routier permettent-ils d'expliquer la proportion de surface communale exposée au ruissellement ?*

Trois hypothèses sont étudiées :

- **H1 :** Une teneur en argile élevée et une faible perméabilité sont associées à une exposition plus importante.
- **H2 :** Une couverture forestière importante est associée à une exposition plus faible.
- **H3 :** La densité des réseaux hydrographique et routier contribue aux différences d'exposition entre communes.

La variable dépendante correspond au pourcentage de surface communale située dans les zones d'aléa cartographiées par l'OFEV. Elle ne représente donc pas une probabilité d'inondation.

## 2. Données et méthodologie

### 2.1 Données utilisées

L'analyse utilise cinq sources principales :

| Données | Source | Caractéristiques |
|---|---|---|
| Aléa de ruissellement | OFEV | Polygones, EPSG:2056 |
| Limites communales | swisstopo, swissBOUNDARIES3D | Précision ±0,5 m |
| Forêts, rivières et routes | swisstopo, swissTLM3D | Données vectorielles, précision forestière 1–3 m |
| Perméabilité des sols | OFAG, Bodeneignungskarte | Échelle 1:200 000 |
| Teneur en argile | ISRIC, SoilGrids | Raster, pixels de 0,002262° × 0,002387° |

Les traitements spatiaux ont été réalisés dans QGIS, principalement en EPSG:2056. Le raster SoilGrids, initialement en EPSG:4326, a nécessité une préparation spécifique.

### 2.2 Préparation des variables

La proportion de surface exposée a été calculée pour chaque commune :

$$
Y_i = \frac{A_{\mathrm{exposée},i}}{A_{\mathrm{commune},i}} \times 100
$$

où les surfaces sont exprimées en m² et $Y_i$ en pourcentage.

Cinq variables explicatives ont été préparées :

- **Argile :** teneur moyenne (%) obtenue par statistiques zonales sur SoilGrids.
- **Forêt :** proportion de surface forestière (%) calculée par intersection.
- **Rivières :** densité du réseau hydrographique (km/km²).
- **Routes :** densité du réseau routier (km/km²).
- **Perméabilité :** classe dominante de l'attribut `WASSERDURC` de l'OFAG.

Les classes de perméabilité utilisées vont de 2 à 6. La valeur −9999 correspond à une information manquante.

Les résultats des 122 communes sont enregistrés dans `resultats/projetindividuel_resultats.gpkg`, dans la couche `input_communes_modele_final`.

La chaîne de traitement est présentée en annexe (figure A1). L'automatisation complète des prétraitements QGIS reste à vérifier.

### 2.3 Modélisation statistique

Une régression linéaire multiple a été réalisée avec Python 3.11.9 et scikit-learn.

Les données ont été divisées en 97 communes d'entraînement et 25 communes de test, avec `random_state=42`.

Au total, 31 combinaisons de variables ont été comparées par validation croisée à cinq plis, selon l'erreur absolue moyenne (MAE).

Le modèle retenu utilise trois variables :

- la teneur moyenne en argile ;
- la couverture forestière ;
- la perméabilité dominante.

La perméabilité est traitée comme une variable catégorielle avec `OneHotEncoder`. Les deux autres variables sont numériques.

Le modèle final a été entraîné sur les 97 communes d'entraînement, puis évalué sur les 25 communes de test.

## 3. Résultats et incertitudes

### 3.1 Performances du modèle

Le modèle retenu obtient une MAE de **5,444 points de pourcentage** en validation croisée.

Sur les 25 communes de test :

| Indicateur | Modèle final | Modèle de référence |
|---|---:|---:|
| MAE | 6,004 | 5,406 |
| RMSE | 7,756 | 6,748 |
| R² | −0,321 | ---- |

Le modèle de référence utilise la moyenne des valeurs d'entraînement.

Le R² négatif indique que le modèle est moins performant qu'une prédiction constante fondée sur la moyenne des observations du jeu de test. Ses erreurs sont également supérieures à celles du modèle de référence calculé à partir de l'entraînement.

Les trois variables retenues ne suffisent donc pas à produire des prédictions fiables. Le modèle a néanmoins été conservé afin d'étudier la répartition spatiale des valeurs prédites et leurs incertitudes.

Les prédictions pour les 122 communes varient de **3,440 % à 44,304 %**.

La figure 1 présente leur répartition spatiale.

**Figure 1 :** Carte de l'exposition au ruissellement de surface prédite dans les communes valaisannes.

### 3.2 Incertitudes d'estimation

Les résidus des 25 communes de test présentent une moyenne de **+1,055 point** et un écart-type de **7,842 points de pourcentage**.

Des intervalles de prédiction conformes à 95 % ont été construits à partir des erreurs absolues du jeu de test, avec une correction pour la taille de l'échantillon.

Le seuil corrigé est de **16,312 points de pourcentage**. Les intervalles sont calculés en ajoutant et en soustrayant cette valeur à chaque prédiction.

Leur largeur initiale est de **32,624 points**.

Après limitation des bornes entre 0 et 100 %, la largeur moyenne est de **31,659 points**. La borne inférieure est ramenée à zéro pour 32 communes.

Ces intervalles sont larges par rapport aux différences entre certaines prédictions. Ils montrent que les estimations doivent être interprétées avec prudence.

La méthode repose notamment sur une hypothèse d'échangeabilité qui peut être fragilisée par les dépendances spatiales entre communes. Les intervalles ne garantissent donc pas une couverture de 95 % pour chaque commune individuellement.

Il s'agit d'intervalles de prédiction et non d'intervalles de confiance sur les coefficients du modèle.

### 3.3 Incertitudes de mesure

Les données géographiques présentent des précisions et résolutions différentes :

- **swissBOUNDARIES3D :** précision géométrique annoncée de ±0,5 m.
- **swissTLM3D :** précision des limites forestières de 1 à 3 m.
- **OFAG :** échelle 1:200 000, impliquant une généralisation des propriétés des sols.
- **SoilGrids :** pixels de 0,002262° × 0,002387°.
- **OFEV :** incertitude quantitative propre à la carte d'aléa : ----.

Ces valeurs caractérisent les données d'origine. Elles ne correspondent pas à une propagation quantitative complète des erreurs jusqu'aux prédictions.

### 3.4 Incertitudes de visualisation et limites

La carte utilise cinq classes de quantiles, représentées par un dégradé allant du jaune au rouge.

Les largeurs des classes varient de **2,7 à 19,7 points de pourcentage**, avec une moyenne de **8,18 points**.

Cette classification facilite la comparaison entre communes, mais masque les variations à l'intérieur des classes. L'agrégation communale ne permet pas non plus de représenter les différences locales d'exposition.

La faible performance du modèle constitue sa principale limite. Le ruissellement dépend également de facteurs comme la topographie et les précipitations, qui ne sont pas directement représentés dans le modèle.

Les résultats doivent donc être considérés comme une analyse exploratoire et non comme des prévisions fiables à l'échelle locale.

## 4. Reproductibilité, métadonnées FAIR et rendu final

Le projet comprend les fichiers principaux suivants :

- `projetindividuel.qgz` : projet QGIS et mise en page cartographique ;
- `notebook_maitre.ipynb` : modélisation, évaluation et calcul des incertitudes ;
- `resultats/projetindividuel_resultats.gpkg` : données spatiales préparées ;
- `resultats/predictions_ruissellement.csv` : prédictions ;
- `resultats/predictions_intervalles_ruissellement.csv` : prédictions et intervalles ;
- `requirements.txt` : dépendances Python ;
- `README.md` : documentation du projet.

Le notebook utilise des chemins relatifs pour le chargement du GeoPackage principal. Sa reproductibilité complète reste toutefois à vérifier, notamment pour les autres chemins et l'exécution de l'ensemble des cellules.

Les prétraitements spatiaux ont été réalisés dans QGIS. Leur automatisation complète n'est pas encore confirmée.

Les principes FAIR sont pris en compte de la manière suivante :

- **Findable :** noms explicites des fichiers et documentation des sources.
- **Accessible :** mise à disposition du projet et des résultats par un lien de téléchargement.
- **Interoperable :** utilisation de formats courants (GeoPackage, GeoTIFF, CSV) et indication des systèmes de coordonnées.
- **Reusable :** conservation du notebook, des paramètres de modélisation et des informations sur les sources et les incertitudes.

Les liens de téléchargement des données, leurs licences et certaines métadonnées restent à vérifier : ----.

Le projet final sera distribué sous forme d'une archive ZIP de moins de 2 Go.

**Informations finales :**

- Versions des bibliothèques : voir `requirements.txt` ; correspondance avec l'environnement du notebook à confirmer.
- Exécution complète du notebook : ----.
- Schéma de traitement : figure A1 en annexe.
- Licences des données : ----.
- Nom et taille de l'archive ZIP : ----.
- Lien de téléchargement OneDrive : ----.
- Adresse du site web : ----.

Le rapport, le notebook et le lien vers l'archive seront accessibles depuis le site web du projet. L'adresse du site sera déposée sur Moodle.

## Figures

**Figure 1 :** Exposition au ruissellement de surface prédite dans les 122 communes valaisannes. Régression linéaire multiple, cinq classes de quantiles.

Fichier : `z rendu final/Carte_predictions_ruissellement_Valais.pdf`

## Annexe

**Figure A1 :** Chaîne de traitement des données, depuis les sources géographiques jusqu'aux prédictions et aux résultats cartographiques.

Fichier : `z rendu final/Figure_A1_chaine_traitement.png`
