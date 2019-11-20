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
1. L'utilisateur clique sur l'onglet **Paramètres**.
2. L'utilisateur clique sur l'onglet **Profil**.
3. L'utilisateur entre son nom d'utilisateur dans son profil.
4. L'utilisateur entre sa taille dans son profil.
5. L'utilisateur entre sa date de naissance dans son profil.
6. L'utilisateur selectionne son sexe dans son profil.
7. L'utilisateur quitte la page de modification du profil.
#### Extensions :
- Aucune
#### Spécifications particulières :
- Les changements sont enregistrées automatiquement.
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
1. L'utilisateur clique sur l'onglet **Paramètres**.
2. L'utilisateur clique sur l'onglet **Préférences**.
3. L'utilisateur choisi l'unité de mesure pour son poids corporel.
4. L'utilisateur choisi l'unité de mesure pour sa glycémie.
5. L'utilisateur choisi l'unité de mesure pour sa taille.
6. L'utilisateur choisi l'unité de mesure de ses breuvages.
7. L'utilisateur choisi l'unité de mesure de ses breuvages d'une journée.
8. L'utilisateur choisi l'unité de mesure de son alcool.
9. L'utilisateur choisi l'unité de mesure pour sa taille.
10. L'utilisateur quitte la page de modification des préférence.
#### Extensions :
- Aucune
#### Spécifications particulières :
- Les changements sont enregistrés automatiquement.
#### Liste des variantes des données et des technologies :
- Entrée: Clavier tactile
#### Fréquence d'occurence :
- Zéro à une fois par semaine.
#### Divers :
- Aucun  

### Cas d'utilisation 3 : Choisir ses catégories de repas et ses humeurs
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
- Les préférences ont été modifiées.
#### Cas nominal : 
1. L'utilisateur clique sur l'onglet **Paramètres**.
2. L'utilisateur clique sur l'onglet **Préférences**.
3. L'utilisateur ajoute une catégorie de repas à la liste.
4. L'utilisateur ajoute une humeur à la liste.
5. L'utilisateur quitte la page de modification des préférences.
#### Extensions :
3.a L'utilisateur modifie une catégorie de repas dans la liste.  
3.b L'utilisateur supprime une catégorie de repas de la liste.  

4.a L'utilisateur modifie une humeur dans la liste.    
4.b L'utilisateur supprime une humeur de la liste.  
#### Spécifications particulières :
- Les changements sont enregistrés automatiquement.
#### Liste des variantes des données et des technologies :
- Entrée: Clavier tactile
#### Fréquence d'occurence :
- Zéro à une fois par semaine.
#### Divers :
- Aucun  

### Cas d'utilisation 4 : Choisir ses paramètres de région
#### Périmètre : 
- La configuration des paramètres, section préférences.
#### Niveau : 
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite gérer ses préférences.
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès : 
- Les préférences ont été modifiées.
#### Cas nominal : 
1. L'utilisateur clique sur l'onglet **Paramètres**.
2. L'utilisateur clique sur l'onglet **Préférences**.
3. L'utilisateur choisi la langue de l'application.
4. L'utilisateur choisi son format de date.
5. L'utilisateur quitte la page de modification des préférences.
#### Extensions :
- Aucune
#### Spécifications particulières :
- Les changements sont enregistrés automatiquement.
#### Liste des variantes des données et des technologies :
- Entrée: Clavier tactile
#### Fréquence d'occurence :
- Une à deux fois.
#### Divers :
- Aucun  

## Maquettes
![Maquette1-1](https://i.imgur.com/yaWXXDb.png)
![Maquette1-2](https://i.imgur.com/nA6UYpb.png)
![Maquette1-3](https://i.imgur.com/sthhOpr.png)
![Maquette1-4](https://i.imgur.com/D1MMmAd.png)

## Liste des cas de tests
- Tester l'interface utilisateur : 
   - Navigation
   - Boutons fonctionnels
   - L'entrée du clavier
- Tester que les informations sont enregistrées automatiquement.
- Tester la liste des catégories repas : 
   - Ajouter une catégorie de repas
   - Supprimer une catégorie de repas
   - Modifier une catégorie de repas
- Tester la liste des humeurs
   - Ajouter une humeur
   - Supprimer une humeur
   - Modifier une humeur