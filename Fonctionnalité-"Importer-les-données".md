## Outils et librairies retenues

## Exigences et besoins
Avoir les données modélisées selon [[Dictionnaire de données]] (voir la section [0-DAL](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur#0---dal-data-access-layer))

## Dictionnaire des données 
Cette fonctionnalité s’appuiera sur tous les dictionnaires de données listés dans [[Dictionnaire de données]].

## Cas d'utilisations
### Cas d'utilisation 1 - Importer les données
#### Périmètre : 
Système d'importation des données
#### Niveau : 
But utilisateur.
#### Acteurs principaux : 
Utilisateur de l'application.
#### Parties prenantes et intérêts : 
- Utilisateur de l'application : L'utilisateur souhaite importer ses données personnelles.
#### Préconditions : 
- Avoir ses données personnelles dans un format accepté par l'application (JSON, CSV).
#### Garanties en cas de succès : 
- Les données de l'utilisateur sont importées dans l'application.
#### Cas nominal : 
1. L'acteur principal clique sur la fonctionnalité **Importer les données**.
2. L'acteur principal clique sur **Choisir la source d'importation**.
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
## Maquettes

## Liste des cas de tests

