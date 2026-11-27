# Rennes Métropole 2050 : quels usages du sol face au changement climatique ?

Projet réalisé dans le cadre de mon Master 1 Géomatique.
Statut : en cours

## Question
Quels usages du sol de Rennes Métropole seront les plus exposés aux effets du changement climatique à l'horizon 2050 ?

## Objectif
Croiser des aléas climatiques (chaleur, inondation) avec les usages du sol pour repérer les zones et les équipements les plus exposés, et produire un inventaire cartographié utile à la décision (adaptation, aménagement, planification).

## Aléas étudiés
1. Chaleur et îlots de chaleur urbains
2. Inondation (Vilaine et Ille)
3. Extension possible : retrait-gonflement des argiles, stress hydrique

## Usages du sol répertoriés
- Habitat
- Établissements sensibles (écoles, crèches, Ehpad, hôpitaux)
- Zones d'activités
- Parkings et surfaces imperméables
- Parcs et espaces verts
- Terres agricoles

## Données
| Besoin | Source |
|---|---|
| Projections climatiques | DRIAS (Météo-France), Climadiag Commune |
| Occupation du sol | OCS GE, BD TOPO (IGN), Corine Land Cover |
| Végétation | Sentinel-2 L2A, 10 m (Copernicus, via Google Earth Engine) |
| Température de surface | Landsat 8/9 (via Google Earth Engine) |
| Zones inondables, argiles | Géorisques |
| Équipements et données locales | data.rennesmetropole.fr |
| Population | INSEE |

Zone d'étude : Rennes Métropole

## Méthode prévue
1. Cadrage de la zone d'étude et collecte des données
2. Cartographie de la végétation (NDVI, Sentinel-2) et de la température de surface (Landsat)
3. Identification des îlots de chaleur
4. Croisement avec les zones inondables
5. Intersection des aléas avec les usages du sol (analyse spatiale)
6. Inventaire des usages exposés et calcul d'indicateurs (nombre d'écoles, de logements, surfaces concernées)
7. Carte de synthèse des zones à risque cumulé
8. Analyse des résultats et des limites

## Outils
QGIS, Python (GeoPandas, Rasterio), Google Earth Engine, PostgreSQL/PostGIS

## Résultats
À venir.

## Limites
À compléter à la fin du projet (résolution des données, incertitude des projections climatiques, etc.).

## Auteure
[Ton prénom et nom] - Étudiante en M1 Géomatique
LinkedIn : [ton lien LinkedIn]
