# Segmentation de nuages de points LiDAR ferroviaires

Détecter automatiquement les rails, les câbles et les mâts dans des scans LiDAR de voies ferrées, à partir de données ouvertes.

![Nuage de points ferroviaire coloré par classe](images/nuage.png)

*Nuage `cloud150` de SemanticRail3D, coloré par classe : rails en bleu-vert, câbles en vert, mâts en jaune, repères en rouge, points non classés en bleu. Visualisation réalisée avec [CloudCompare](https://www.cloudcompare.org/), un logiciel libre dédié aux nuages de points.*

**État : projet en cours.** La préparation des données et le calcul des descripteurs sont faits. L'entraînement du modèle est la prochaine étape.

## Démarche

1. **Préparation** (`01_data_preprocessing.ipynb`) : lecture des fichiers LAZ, suppression des points isolés avec PDAL, puis réduction à un point par voxel de 10 cm.
2. **Descripteurs géométriques** (`02_descripteur_modelisation.ipynb`) : pour chaque point, analyse en composantes principales des voisins dans un rayon de 50 cm. On en tire la linéarité, la planéité, la sphéricité, la verticalité et le nombre de voisins.
3. **Modélisation** (à venir) : entraînement sur deux nuages, test sur un troisième jamais vu, évaluation par l'IoU de chaque classe.
4. **Application** (à venir) : test qualitatif sur un nuage de SNCF Réseau.

## Données

Seul `cloud150.laz`, issu de SemanticRail3D et non modifié, est inclus comme exemple. Les autres fichiers sont à télécharger.

| Jeu de données | Usage | Licence |
|---|---|---|
| [SemanticRail3D](https://zenodo.org/records/11143767) | Entraînement et test (nuages annotés) | CC BY 4.0 |
| [SNCF Réseau, nuage de points 3D](https://ressources.data.sncf.com/explore/dataset/nuage-points-3d/) | Application (sans annotation des rails, câbles et mâts) | ODbL |

Fichiers utilisés, à placer ainsi :

```
donnees/
  semanticrail3d/   cloud150.laz, cloud280.laz, cloud350.laz
  sncf/             railway_000040.laz
```

La signification des classes est décrite dans `donnees/SOURCES.txt`.

## Installation

Avec conda, recommandé car PDAL s'installe plus facilement ainsi :

```
conda create -n lidar -c conda-forge python=3.12 numpy scipy laspy lazrs-python python-pdal scikit-learn lightgbm jupyterlab
conda activate lidar
jupyter lab
```

Lancer ensuite les notebooks dans l'ordre.

## Auteur

Ange Patrick WABO TEINGUA
