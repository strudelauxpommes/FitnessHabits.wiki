## Outils et librairies retenues
Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins
Pour les exigences, voir  la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur).

## Dictionnaire des données 
Voir la section [1-Paramètres](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur#1---param%C3%A8tres) dans le [[Dictionnaire de données]]

## Cas d'utilisations

### Cas d'utilisation 1 : Gérer le profil
#### Périmètre : 
- La configuration des paramètres, section profil.
#### Niveau : 
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite gérer son profil.
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès : 
- Le profil à été modifié.
#### Cas nominal : 
- L'utilisateur clique sur l'onglet **Paramètres**.
- L'utilisateur clique sur l'onglet **Profil**.
- L'utilisateur entre son nom d'utilisateur dans son profil.
- L'utilisateur entre sa taille dans son profil.
- L'utilisateur entre sa date de naissance dans son profil.
- L'utilisateur selectionne son sexe dans son profil.
- L'utilisateur quitte la page de modification du profil.
#### Extensions :
- Aucune
#### Spécifications particulières :
- Aucune
#### Liste des variantes des données et des technologies :
- Entrée: Clavier tactile
#### Fréquence d'occurence :
- Une à deux fois.
#### Divers :
- Aucun

### Cas d'utilisation 2 : Choisir ses unités de mesures
#### Périmètre : 
- La configuration des paramètres, section préférence.
#### Niveau : 
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite gérer ses préférences.
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès : 
- Le profil à été modifié.
#### Cas nominal : 
- L'utilisateur clique sur l'onglet **Paramètres**.
- L'utilisateur clique sur l'onglet **Profil**.
- L'utilisateur choisi l'unité de mesure pour son poids corporel.
- L'utilisateur choisi l'unité de mesure pour sa taille.
- L'utilisateur choisi l'unité de mesure de ses breuvages.
- L'utilisateur choisi l'unité de mesure de ses breuvages d'une journée.
- L'utilisateur choisi l'unité de mesure de son alcool.
- L'utilisateur choisi l'unité de mesure pour sa taille.
- L'utilisateur quitte la page de modification du profil.
#### Extensions :
- Aucune
#### Spécifications particulières :
- Aucune
#### Liste des variantes des données et des technologies :
- Entrée: Clavier tactile
#### Fréquence d'occurence :
- Zéro à une fois par semaine.
#### Divers :
- Aucun

### Cas d'utilisation 3 : Choisir ses repas
#### Périmètre : 
- La configuration des paramètres, section préférence.
#### Niveau : 
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite gérer ses préférences.
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès : 
- Le profil à été modifié.
#### Cas nominal : 
- L'utilisateur clique sur l'onglet **Paramètres**.
- L'utilisateur clique sur l'onglet **Profil**.
- L'utilisateur choisi sa liste de repas de la journée.
- L'utilisateur quitte la page de modification du profil.
#### Extensions :
- Aucune
#### Spécifications particulières :
- Aucune
#### Liste des variantes des données et des technologies :
- Entrée: Clavier tactile
#### Fréquence d'occurence :
- Zéro à une fois par semaine.
#### Divers :
- Aucun

### Cas d'utilisation 4 : Choisir ses paramètres de région
#### Périmètre : 
- La configuration des paramètres, section préférence.
#### Niveau : 
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite gérer ses préférences.
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès : 
- Le profil à été modifié.
#### Cas nominal : 
- L'utilisateur clique sur l'onglet **Paramètres**.
- L'utilisateur clique sur l'onglet **Profil**.
- L'utilisateur choisi la langue de l'application.
- L'utilisateur choisi son format de date.
- L'utilisateur quitte la page de modification du profil.
#### Extensions :
- Aucune
#### Spécifications particulières :
- Aucune
#### Liste des variantes des données et des technologies :
- Entrée: Clavier tactile
#### Fréquence d'occurence :
- Une à deux fois.
#### Divers :
- Aucun


## Liste des cas de tests
- Tester l'interface utilisateur (la navigation, les boutons,les onglets, etc)
- Tester que les informations sont enregistrées automatiquement.
- Tester la liste des repas (ajouter un repas, modifier un repas, supprimer un repas)