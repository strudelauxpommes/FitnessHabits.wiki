## Outils et librairies retenues
Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins

## Dictionnaire des données 
Voir la section [Format de date](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-données-%3A-Schéma-général-et-paramètres-utilisateur#format-de-date) dans le [Dictionnaire de données :  Schéma général et paramètres utilisateur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur)

Voir la section [Changement de date](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-données-%3A-Changement-de-date) dans le [[Dictionnaire de données]]

 
## Contrainte
La date ne peut jamais être dans le futur

La date ne peut jamais être plus de 3 mois en arrière hors importation

## Cas d'utilisations
### Cas d'utilisation 1 : Changer la date actuelle
<details> 

#### Périmètre :
- La saisie des données dans l'application
#### Niveau :
- But utilisateur
#### Acteurs principaux :
- L'utilisateur
#### Parties prenantes et intérêts :
- L'utilisateur souhaite entrer des données pour une date antérieure
#### Préconditions :
- L'utilisateur à déjà lancé l'application.
#### Garanties en cas de succès :
- Les données entrées sont bien sauvegardées à la date sélectionnée
#### Cas nominal :
- L'utilisateur clique sur la date
- L'utilisateur choisie une date antérieur dans une limite de trois mois
- L'utilisateur clique sur "Enter", le sélecteur de date disparaît , la date est validée, un indicateur apparaît pour signaler que nous ne sommes pas à la date du jour.
#### Extensions : 
- Aucune
#### Fréquence d’occurrence :
- Rarement 

</details> 
 
## Maquettes
<img src="https://i.imgur.com/xaQwboA.jpg" alt="screen1" width="285" height="601" border="5">
<img src="https://i.imgur.com/lu7pJ06.jpg.jpg" alt="screen1" width="285" height="601" border="5"> <br />
<img src="https://i.imgur.com/i2H5qga.jpg" alt="screen1" width="285" height="601" border="5">
<img src="https://i.imgur.com/vX1NRsx.jpg" alt="screen1" width="285" height="601" border="5">

## Liste des cas de tests
- Tester le cas d'utilisation 1
- Tester le changement de format de date
- Tester une date hors limite
