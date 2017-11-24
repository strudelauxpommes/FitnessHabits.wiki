# Structure
Les donnés sont stockées dans une base de données SQLite. Pour les différentes sections de l'application il y aura une ou plusieurs tables pour stocker les données

L'accès aux données se fera par le biais de `repository` qui contiennent des méthodes d'accès aux différentes données possibles retournées sous forme de LiveData.

Cette donne peut ensuite être utilisé pour la vue. Au niveau du modèle-vue il est recommandé de découpler les données pour l'affichage. Exemple, convertir Activité (id, nom, qté) en 3 live data séparés pour l'affichage, découplant ainsi celui-ci des données.

Le repository permet aussi d'ajouter des données, il faut donc construire l'objet de données et l'envoyer en paramètre de méthode.