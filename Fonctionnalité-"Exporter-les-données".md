## Cas d'utilisations
### Cas d'utilisation 1 - Exporter les données
#### Périmètre : 
Système d'exportation des données
#### Niveau : 
But utilisateur.
#### Acteurs principaux : 
Utilisateur de l'application.
#### Parties prenantes et intérêts : 
- Utilisateur de l'application : L'utilisateur souhaite exporter ses données personnelles.
#### Préconditions : 
- Avoir entré des données auparavant dans l'application.
#### Garanties en cas de succès : 
- Les données de l'utilisateur sont exportées dans le format choisi.
#### Cas nominal : 
1. L'acteur principal clique sur la fonctionnalité **Exporter les données**.
2. L'acteur principal clique sur l'option **Toutes les catégories**.
3. L'acteur principal choisi les dates des données qu'il veut exporter.
4. L'acteur principal clique sur le bouton **Exporter**.
5. L'application affiche un message de confirmation à l'acteur principal.
#### Extensions :
- 3a. Les dates sélectionnées ne sont pas valides.
    - 3a1. L'application affiche un message d'erreur spécifiant la ou les dates invalides.
- 5a. L'exportation de données n'est pas complétées.
    - 5a1. L'application affiche un message d'erreur à l'acteur principal.
#### Spécifications particulières :
Aucune.
#### Liste des variantes des données et des technologies : 
- Entrée : Clavier tactile d'un téléphone intelligent.
- Sortie : Fichier dans le format demandé.
#### Fréquence d'occurence : 
Zéro à quelques fois par semaine
#### Divers :  
Aucun.

## Liste des cas de tests
- Tester le use case (cas nominal et extensions) d'export d'un fichier.
- Tester l'export d'un fichier, mais que l'application n'ait pas de données.
    - S'assurer que le module d'exportation gère le fait qu'il n'y ait pas de données dans l'application.
- Tester l'export d'un fichier, mais interrompre l'exportation(batterie morte, fermer l'application).
    - S'assurer lors de l'exportation que les données soient persistées malgré une interruption matérielle ou interruption humaine.