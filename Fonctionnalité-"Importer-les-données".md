## Outils et librairies retenues
Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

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
3. L'acteur principal navigue à travers le système de fichier de son téléphone pour sélectionner le fichier qu'il désire importer.
4. L'Application affiche un message et détecte le format de fichier sélectionné.
5. L'application affiche un message en décrivant le nombre d'entrées trouvées.
6. L'acteur principal confirme l'importation des données.
7. L'application confirme l'importation des données.
#### Extensions :
- 4a. Le fichier sélectionné n'est pas dans un format valide pour l'application.
    - 4a1. Un message d'erreur est affiché à l'acteur principal et est invité à choisir un autre fichier.
- 5a. L'application détecte des entrées invalides lors de l'analyse du fichier à importer.
    - 5a1. L'application affiche un message à l'acteur principal lui indiquant que certaines données sont invalides et demande la confirmation de l'importation des données valides.
- 7a. L'importation de données n'est pas complétées.
    - 7a1. L'application affiche un message d'erreur à l'acteur principal et est réinvité à essayer à nouveau une importation de données.
#### Spécifications particulières :
Aucune.
#### Liste des variantes des données et des technologies : 
- Entrée : Accès au système de fichiers du téléphone intelligent par l'application.
#### Fréquence d'occurence : 
1 à 2 fois par année.
#### Divers :  
Aucun.
## Maquettes

## Liste des cas de tests
- Tester le cas d'utilisation (cas nominal et extensions) d'exportation d'un fichier.
- Tester l'importation d'un fichier, mais que le fichier ne contienne pas de données.
    - S'assurer que le module d'importation gère le fait qu'il n'y ait pas de données dans le fichier.
- Tester l'importation d'un fichier, mais interrompre l'importation(batterie morte, fermer l'application).
    - **TODO**