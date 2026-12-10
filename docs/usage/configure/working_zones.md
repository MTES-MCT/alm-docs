# Définir l'emprise et les zones de travail

## Emprise

L'emprise est la zone géographique qui sera concernée par la collecte de données.

Dans beaucoup de situations la collecte se fera à l'échelle d'une commune ou d'une agglomération. Il est alors possible de chercher directement par son nom une commune ou un établissement public de coopération intercommunale (EPCI).

Si ce n'est pas le cas, il est possible d'envoyer une géométrie (Polygone) au format GeoJSON.


## Zones de travail

Les zones de travail permettent de maintenir une liste de signets au sein de l'emprise.
Une zone de travail est définie par sa géométrie (de type MultiPolygon), son nom, et un éventuel point central.

Les statistiques de suivi de la collecte permettent de connaître à tout moment le linéaire de cheminement tracé et audité par zone de travail.

La configuration des zones de tarvail se faut en envoyant un fichier GeoJSON.

![Capture d'écran de la page de configuration de l'emprise et des zones de travail](/img/app_configure_working_zones_page.png)
