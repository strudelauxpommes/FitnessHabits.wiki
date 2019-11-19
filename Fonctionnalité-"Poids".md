## Description
Pour une description détaillée de la fonctionnalité , visitez la page "issues" du poids : https://github.com/strudelauxpommes/FitnessHabits/issues/21

## Outils et librairies retenues

Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins

- le calcul de L'IMC requiert la [taille](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur#unit%C3%A9-de-mesure-de-la-glyc%C3%A9mie)  de l'utilisateur, qui est contenu dans le profil de l'utilisateur

- La date active



## Dictionnaire des données 

Voir la section [Unité de mesure du poids](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur#unit%C3%A9-de-mesure-du-poids) dans le [[Dictionnaire de données]] 



## Cas d'utilisations

### Cas d'utilisation 1 : Entrez le poids
#### Périmètre : 

#### Niveau : 
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite ajouter son poid dans l'application.
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès : 
- Le poid de l'utilisateur est ajouté aux données de l'application
#### Cas nominal : 
1. L'utilisateur clique sur l'onglet **Poids**.
2. L'utilisateur entre son poids , selon l'unité de mesure contenu dans ses paramètres
3. L'utilisateur entre son pourcentage de gras, ou laisse 0 pour ne pas l'entrez.
4. L'utilisateur clique sur "Enter", le clavier disparaît , l'IMC est calculé et affiché.

#### Extensions :

-Aucune

## Maquettes

![maquette](https://i.imgur.com/nT0e7AA.png "Maquette")

Dépot Github: https://github.com/by94/fhp 

## Liste des cas de tests
- Tester le cas d'utilisation nominal 
- Tester le calcul de l'IMC
- Tester l'ajout du poids à la couche des données