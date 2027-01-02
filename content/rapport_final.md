# Rapport final

## Répartition spatiale des équipements sportifs et de loisirs dans quatre districts du canton de Vaud

**Alessandro Le Goff – Géoinformatique II – Université de Lausanne, 2026**

## Téléchargement du projet complet

L'ensemble des géodonnées, du projet QGIS, des notebooks Python,
des figures et des instructions de reproduction est disponible
dans l'archive suivante :

[Télécharger le projet complet (ZIP – 72,1 Mo)](https://unils-my.sharepoint.com/:u:/r/personal/alessandro_legoff_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Falessandro%5Flegoff%5Funil%5Fch%2FDocuments%2FLeGoff%5FAlessandro%5Fprojet%2Ezip&parent=%2Fpersonal%2Falessandro%5Flegoff%5Funil%5Fch%2FDocuments&share=cQrYORZFInFbRrMlzn2gLbavEgUDgabhQEaIZxxkg3bjawxQVg)

## 1. Contexte et objectifs

La répartition des équipements sportifs et de loisirs constitue un enjeu d'aménagement du territoire, notamment en raison des différences entre les espaces urbains, périurbains et ruraux. En effet, les territoires densément peuplés disposent potentiellement d'une offre plus importante, tandis que les équipements peuvent être plus dispersés dans les espaces ruraux.

Cette étude porte sur quatre districts du canton de Vaud : Lausanne, Ouest lausannois, Morges et Gros-de-Vaud car ces territoires présentent des caractéristiques démographiques et spatiales contrastées.

### Question de recherche

Dans quelle mesure la densité de population, la proximité des centres urbains et la densité du réseau de circulation locale permettent-elles d'expliquer la répartition spatiale des équipements sportifs et de loisirs ?

### Hypothèses

- **H1 :** les secteurs densément peuplés disposent d'un nombre plus important d'équipements.
- **H2 :** le nombre d'équipements diminue avec l'éloignement des centres urbains.
- **H3 :** une densité élevée du réseau de circulation locale est associée à un nombre plus important d'équipements.

## 2. Méthodologie

### 2.1. Géodonnées

| Données | Fournisseur et lien de téléchargement | Type ou résolution | Rôle |
|---|---|---|---|
| Limites administratives | [swisstopo – swissBOUNDARIES3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d) | Polygones | Zone d'étude et X2 |
| Population résidente | [OFS – STATPOP 2025](https://data.geo.admin.ch/browser/index.html#/collections/ch.bfs.statistik-bevoelkerung_haushalte/items/statistik-bevoelkerung_haushalte_2025) | Grille de 100 m | X1 |
| Équipements sportifs et de loisirs | [OpenStreetMap](https://www.openstreetmap.org) | Points et polygones | Y |
| Réseau de circulation locale | [OpenStreetMap](https://www.openstreetmap.org) | Lignes | X3 |

Les données ont été téléchargées le 5 novembre 2026 et sont traitées dans le système de coordonnées suisse CH1903+ / LV95 (EPSG:2056). Les noms des couches, les licences et les caractéristiques détaillées sont documentés dans le notebook maître.

L'incertitude de mesure concerne notamment les données OpenStreetMap. Parmi les 2 580 objets retenus, 2 199, soit 85,23 %, ne disposent pas d'informations renseignant leurs conditions d'accès. L'accessibilité effective des équipements ne peut donc pas toujours être garantie.

La résolution des données STATPOP implique également une généralisation spatiale. La distance maximale entre le centre et un coin d'une cellule de 100 m atteint 70,71 m. Cette valeur représente une limite géométrique de la representation par centroïde et non une erreur de position mesurée.

Les limites administratives swissBOUNDARIES3D présentent une précision géométrique annoncée de ± 0,5 m. En revanche, la précision positionnelle et l'exhaustivité des équipements OpenStreetMap ne peuvent pas être quantifiées précisément sans données de référence supplémentaires.

### 2.2. Chaîne de prétraitements

Les données ont été préparées à l'aide de QGIS et de Python. Les équipements sont sélectionnés selon leur catégorie, découpés à la zone d'étude, convertis en points représentatifs lorsque nécessaire, puis regroupés dans une couche unique.

Une grille régulière de 1 km² constitue l'unité spatiale commune. Quatre variables sont calculées pour chaque cellule :

- Y : nombre d'équipements sportifs et de loisirs.
- X1 : densité de population (habitants/km²).
- X2 : distance minimale aux territoires communaux de Lausanne ou Morges (km).
- X3 : densité du réseau de circulation locale (km/km²).

Sur les 926 cellules initiales, seules les cellules habitées dont au moins 50 % de la superficie appartient à la zone d'étude sont conservées. Le tableau d'analyse comprend ainsi 548 observations, dont 270 sans équipement.

Les prétraitements Python sont automatisés dans le notebook maître, à partir des données disponibles dans le GeoPackage. Le schéma de la chaîne est présenté en annexe.

### 2.3. Modélisation

Une régression linéaire multiple est réalisée après transformation logarithmique du nombre d'équipements selon la formule ln(1 + Y), afin de réduire l'asymétrie de sa distribution.

Les observations sont séparées en blocs spatiaux de 5 km, comprenant 429 cellules d'entraînement et 119 cellules de test. Cette méthode permet de limiter la dépendance spatiale entre les observations utilisées pour entraîner et évaluer le modèle. Trois modèles sont comparés par validation croisée spatiale.

## 3. Résultats

### 3.1. Répartition spatiale et relations entre les variables

La répartition des équipements révèle une concentration importante autour de Lausanne et de plusieurs pôles secondaires, notamment dans la région morgienne.

L'analyse exploratoire montre une corrélation positive entre le nombre d'équipements et la densité de population (r = 0,75), ainsi qu'avec la densité du réseau local (r = 0,76). À l'inverse, la distance aux communes urbaines présente une corrélation négative (r = -0,40).

Une forte corrélation entre la densité de population et celle du réseau local (r = 0,92) indique cependant un risque de multicolinéarité.

![Répartition spatiale des variables explicatives](figure_2_variables_explicatives.png)

*Figure 1 – Répartition spatiale des trois variables explicatives.*

### 3.2. Performances du modèle

| Modèle | RMSE moyen en validation croisée |
|---|---:|
| M1 – Modèle complet | 1,027 |
| M2 – Sans réseau local | 1,208 |
| M3 – Sans population | **0,873** |

Le modèle M3 est retenu en raison de ses meilleures performances en validation croisée. Il utilise la distance aux communes urbaines et la densité du réseau local.

Sur les données de test, il obtient un R² de 0,449, une MAE de 0,558 et un RMSE de 0,688, calculés sur l'échelle logarithmique.

![Répartition observée et prédite](figure_1_observations_predictions.png)

*Figure 2 – Comparaison des observations et des prédictions du modèle.*

Le modèle reproduit relativement bien la concentration des équipements autour de Lausanne, mais représente moins précisément certains pôles secondaires.

![Résidus du modèle](figure_3_residus.png)

*Figure 3 – Répartition spatiale des résidus sur les cellules de test.*

Le coefficient associé à la distance aux communes urbaines est négatif (−0,041), tandis que celui associé à la densité du réseau local est positif (+0,106).

Ces résultats vont dans le sens des hypothèses H2 et H3. Les coefficients sont toutefois exprimés sur l'échelle logarithmique et ne peuvent pas être directement interprétés comme des variations du nombre d'équipements.

L'hypothèse H1 est soutenue par les corrélations observées, mais l'effet propre de la densité de population reste difficile à isoler en raison de sa forte corrélation avec la densité du réseau local.

### 3.3. Incertitudes et limites

Des intervalles de prédiction à 95 % sont calculés afin d'estimer l'incertitude associée à chaque valeur individuelle prédite.

Ces intervalles couvrent 96,64 % des observations de test. Leur largeur médiane est de 8,4 équipements, mais leur largeur maximale atteint 949,19 équipements. Au total, 20 cellules, soit 3,65 % des observations, présentent un intervalle supérieur à 100 équipements.

![Incertitudes des prédictions](figure_4_incertitudes.png)

*Figure 4 – Largeur des intervalles de prédiction à 95 %.*

Les incertitudes les plus importantes se concentrent principalement autour de Lausanne. Le retour de l'échelle logarithmique à l'échelle initiale peut notamment produire des prédictions très élevées. De plus, La visualisation implique une généralisation spatiale : une cellule de 1 km présente une distance maximale de 707,11 m entre son centre et ses coins. Le regroupement des valeurs en classes masque certaines différences, notamment pour les intervalles d'incertitude supérieurs à 100 équipements. Et Finalement, les résultats mettent en évidence des relations entre les caractéristiques territoriales et la répartition des équipements. Toutefois, ils ne permettent pas d'établir de causalité ni de mesurer directement l'accessibilité réelle en termes de temps de déplacement.

## 4. Données et métadonnées

Les données sont centralisées dans un GeoPackage structuré en quatre groupes : source, temp, input et results. Les métadonnées des 22 couches sont renseignées dans QGIS.

Le projet comprend le GeoPackage, le projet QGIS, le notebook maître documenté, les figures, le fichier README et le fichier d'environnement Python.

L'utilisation de formats standards, de chemins relatifs et d'une graine aléatoire fixe contribue à respecter les principes FAIR et à permettre la reproduction des analyses.

Le notebook maître est disponible dans la rubrique « Projet individuel » du site. L'archive contenant l'ensemble du projet est téléchargeable depuis le début du présent rapport.

## Utilisation de l'intelligence artificielle

J’ai utilisé ChatGPT comme outil d’assistance pour la rédaction, la reformulation de certains passages, ainsi que pour comprendre, corriger et structurer mon code Python.

## Annexe – Schéma de la chaîne de prétraitements

![Chaîne de prétraitements](schema_pretraitements_final.png)

*Figure A1 – Chaîne de prétraitements automatisée et construction du tableau d'analyse.*
