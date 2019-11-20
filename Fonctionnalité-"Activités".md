## Description
La description détaillée de la fonctionnalité se retrouve sur la page "issues" dans la section "Activités (Section Sommaire)" et dans la section "Activités (Section Détaillée)":
- https://github.com/strudelauxpommes/FitnessHabits/issues/6
- https://github.com/strudelauxpommes/FitnessHabits/issues/7

## Outils et librairies retenues

Les outils et librairies sont dans la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins

- Entrée utilisateur (Nom de l'activité, temps et intensité)
- Date courante (Équipe Océan)

## Dictionnaire des données

Voir la section [Activités](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Activit%C3%A9s) dans le [[Dictionnaire de données]].

## Cas d'utilisations

### Cas d'utilisation 1 : Ajouter une activité à l'effort quotidien

#### Périmètre :

* Section Activités

#### Niveau :

#### Acteurs principaux :

* Utilisateur

#### Parties prenantes et intérêts :

* L'utilisateur souhaite ajouter une activité realisée au courant de la journée active

#### Préconditions :

* L'application est lancée

#### Garanties en cas de succès :

* Les données de l'activité réalisée sont rentrées dans l'application et le total de la durée ainsi que le total de l'effort d'entrainement de la journée sont mis à jour

#### Cas nominal :

1. L'utilisateur clique sur la section Activités
2. L'utilisateur clique sur le '+'
3. L'utilisateur choisi l'activité qu'il souhaite ajouter
4. L'utilisateur sélectionne la durée de l'activité
5. L'utilisateur sélectionne l'intensité de l'activité
6. L'utilisateur ajoute un commentaire
7. L'utilisateur valide

### Cas d'utilisation 2 : Modifier une activité

#### Périmètre :

* Section Activités

#### Niveau :

#### Acteurs principaux :

* Utilisateur

#### Parties prenantes et intérêts :

* L'utilisateur souhaite modifier une activité

#### Préconditions :

* L'application est lancée

#### Garanties en cas de succès :

* Les données de l'activité sont modifiées dans l'application et le total de la durée ainsi que le total de l'effort d'entrainement de la journée sont mis à jour

#### Cas nominal :

1. L'utilisateur clique sur la section Activités
2. L'utilisateur effectue un appui long sur une activié
3. L'utilisateur modifie la durée de l'activité
5. L'utilisateur modifie l'intensité de l'activité
6. L'utilisateur modifie le commentaire
7. L'utilisateur valide

### Cas d'utilisation 3 : Ajouter une nouvelle activité à la liste d'activités

#### Périmètre :

* Section Activités

#### Niveau :

#### Acteurs principaux :

* Utilisateur

#### Parties prenantes et intérêts :

* L'utilisateur souhaite ajouter une nouvelle activité à la liste d'activités de l'application

#### Préconditions :

* L'application est lancée

#### Garanties en cas de succès :

* Les données de l'activité sont ajoutées dans l'application

#### Cas nominal :

1. L'utilisateur clique sur la section Activités
2. L'utilisateur clique sur '+'
3. L'utilisateur entre le nom de l'activité
3. L'utilisateur modifie la durée par défaut de l'activité
5. L'utilisateur modifie l'intensité par défaut de l'activité
6. L'utilisateur modifie le commentaire par défaut de l'activité
7. L'utilisateur valide

### Cas d'utilisation 4 : Ajouter une activité en favori

#### Périmètre :

* Section Activités

#### Niveau :

#### Acteurs principaux :

* Utilisateur

#### Parties prenantes et intérêts :

* L'utilisateur souhaite faire d'une activité l'une des favorites

#### Préconditions :

* L'application est lancée

#### Garanties en cas de succès :

* Une activité est identifiée comme favori dans l'application

#### Cas nominal :
1. L'utilisateur clique sur la section Activités
2. L'utilisateur effectue un appuie long sur une activité
3. L'utilisateur clique sur l'étoile
4. L'utilisateur valide

## Maquettes

![Maquette](https://i.imgur.com/rWTmREw.png "Maquette sommaire")
![Maquette](https://i.imgur.com/Chwq4c5.png "Maquette détaillé")

## Liste des cas de tests

*  Tester le cas nominal du Cas d'utilisation 1 
    - Vérifier que les données entrées par l'utilisateur sont recueillies par l'application
*  Tester le cas nominal du Cas d'utilisation 2
    - Vérifier que les nouvelles données correspondent à celles entrées par l'utilisateur
*  Tester le cas nominal du Cas d'utilisation 3
    - Vérifier que l'activité ajoutée se retrouve dans la nouvelle liste d'activités
*  Tester le cas nominal du Cas d'utilisation 4
    - Vérifier que l'activité est identifiée comme favori
    - S'assurer qu'on ne dépasse pas le nombre maximal d'activités favorites autorisées