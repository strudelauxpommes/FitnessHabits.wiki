## Outils et librairies retenues
Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins
- Avoir les données modélisées selon [[Dictionnaire de données]] (voir la section [0-DAL](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur#0---dal-data-access-layer))
- Avoir le [format CSV]() permettant l'exploitation viable des données dans un chiffrier ou une application tierce.

### Format de sortie CSV
Le fichier d'export CSV devra comprendre un certain nombre de colonnes résumant les différentes catégories de l'Application. Chaque ligne correspondra à une date de jour. Comme colonnes, nous avons à chaque jour :

Sommeil:
- **Sommeil Total** : total des périodes de sommeil
- **Sommeil Début** : la date(heure) de début de la toute première période de sommeil
- **Sommeil Fin** : la date(heure) de fin de la toute dernière période de sommeil
- **Sommeil Nombre d'interruptions**: le nombre interruptions de sommeil pendant la période totale

Nourriture: (les colonnes des repas doivent **tenir compte de la liste des repas** fournie par `preferences/listeRepas`)
- **Déjeuner** : agréger les macronutriments (protéines, lipides, glucides, fibres)
- **Collation AM** : (idem)
- **Dîner** : (idem)
- **Collation PM** : (idem)
- **Souper** : (idem)
- **Collation du soir** : (idem)
- **Total** : total des macronutriments pour le jour

Activités physiques: 
- Une seule colonne **Activités Physiques** dont le contenu est la concaténation de de description d'activité
    * Une description d'activité comprend : intitulé de l'activité, sa durée et son intensité

Breuvages:
- **Breuvages Total** : quantité/volume total de tous les breuvages consommés par jour
- **Breuvages Commentaires** : commentaire ou description sur la consommation des breuvages

Alcool:
- TODO

Glycémie:
- TODO

Poids:
- TODO

 

## Dictionnaire des données 
Cette fonctionnalité s’appuiera sur tous les dictionnaires de données listés dans [[Dictionnaire de données]].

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
2. L'acteur principal clique sur l'option **Toutes les catégories** ou clique sur les catégories à exporter.
3. L'acteur principal choisi l'intervalle de dates des données à exporter.
5. L'acteur principal choisi le format CSV pour le fichier d'exportation.
4. L'acteur principal clique sur le bouton **Exporter**.
6. L'application affiche un message de confirmation à l'acteur principal.
7. L'acteur principal confirme son choix.
8. L'application lance l'exportation des données dans un fichier CSV.
9. L'application affiche un message décrivant que l'exportation a réussi.
#### Extensions :
- 3a. Les dates sélectionnées ne sont pas valides.
    - 3a1. L'application affiche un message d'erreur spécifiant la ou les dates invalides et invite l'acteur principal à saisir de nouvelles dates.
- 5a. L'acteur souhaite exporter ses données dans le format JSON.
    - 5a1. L'acteur recommence le processus d'exportation de données en sélectionnant JSON dans le format du fichier d'exportation.
- 8a. L'exportation de données n'est pas complétées.
    - 8a1. L'application affiche un message d'erreur à l'acteur principal et il est réinvité à essayer à nouveau une exportation de données.
#### Spécifications particulières :
Aucune.
#### Liste des variantes des données et des technologies : 
- Entrée : Clavier tactile d'un téléphone intelligent.
- Sortie : Fichier dans le format demandé.
#### Fréquence d'occurrence : 
Zéro à quelques fois par semaine
#### Divers :  
Aucun.

## Maquettes
![cover](https://drive.google.com/uc?export=view&id=1jVWI4jzjhu9VHyN3_LX4Sqb4qMXuoVsC)
![export_0](https://drive.google.com/uc?export=view&id=1FD4Ni2Wd_50QfwFAfuGyk5d2Ifj1P61i)
![export_1](https://drive.google.com/uc?export=view&id=1UqS5DGwvrm_J75mHpFFeuFljrnWdvr1x)
![export_2](https://drive.google.com/uc?export=view&id=1sUBTUKm6AuwbhNl87mqc7-TryG1ejJ_5)

## Liste des cas de tests
- Tester le cas d'utilisation (cas nominal et extensions) d'exportation d'un fichier.
- Tester l'exportation de données, avec aucune donnée dans l'application.
    - S'assurer que le module d'exportation gère le fait qu'il n'y ait pas de données dans l'application.
- Tester l'exportation d'un fichier, mais interrompre l'exportation (batterie morte, fermer l'application).
    - S'assurer lors de l'exportation que les données soient partiellement exportées malgré une interruption matérielle ou humaine.