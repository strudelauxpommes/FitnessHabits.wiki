## Description

Pour une description détaillée de la fonctionnalité , visitez la page "issues" de la glycémie:
https://github.com/strudelauxpommes/FitnessHabits/issues/69

## Outils et librairies retenues

Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins

- Date courrante (Équipe Océan) 
- Entrée Utilisateur ( taux de glycémie)


## Dictionnaire des données 

Voir la section [Unité de mesure glycémie](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur#unit%C3%A9-de-mesure-de-la-glyc%C3%A9mie) dans le [[Dictionnaire de données]] 


## Cas d'utilisations

### Cas d'utilisation 1 : Entrez le taux de glycémie
#### Périmètre : 

#### Niveau : 
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite ajouter son taux de glycémie à l'application
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès : 
- Le taux de glycémie de l'utilisateur est ajouté aux données de l'application.
#### Cas nominal : 
1. L'utilisateur clique sur l'onglet **Glycémie**.
2. L'utilisateur entre son taux de glycémie , selon l'unité de mesure contenu dans ses paramètres
3. L'utilisateur clique sur "Enter", le clavier disparaît , le taux de glycémie est calculé, un message adapté au niveau de glycémie est affiché à l'utilisateur.


## Maquettes

![Maquette](https://i.imgur.com/svQ4eCU.png "Maquette")

Dépot Github: https://github.com/by94/fhp 


## Liste des cas de tests

- Tester le cas nominal
- Tester l'ajout du taux de glycémie à la couche des données
