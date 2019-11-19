## Outils et librairies retenues
Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins
Pour les exigences, voir  la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur).

## Dictionnaire des données 
Voir la section [Dictionnaire des données](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-données-:-Nourriture)


## Cas d'utilisations

### Cas d'utilisation 1  : Ajouter nourriture 
#### Périmètre :  
     page d’accueil -> page sommaire -> page ajout nourriture 
#### Niveau : 
     But utilisateur
#### Acteurs principaux : 
     Utilisateur

#### Parties prenantes et intérêts :  
     L'utilisateur veut ajouter  la nourriture qu'il vient de consommer
#### Préconditions : 
     L'utilisateur doit être sur la page sommaire 
#### Garanties en cas de succès : 
    - La nourriture doit être enregistré dans la base donnée 
    - La nourriture doit apparaître dans la page sommaire
#### Cas nominal : 
     1. L'utilisateur clique sur Nourriture 
     2. L'utilisateur clique sur le repas de la journée qu'il vient de manger 
     3. L'utilisateur ajoute le nom de la nourriture 
     4. L'utilisateur remplit les cases suivantes : taille de la portion ,quantité de portion , quantité de glucide ,quantité de protéine ,  quantité de lipide 

#### Fréquence d'occurence :
     Plusieurs fois par jour, à chaque fois que l'utilisateur mange.

<br/>
<br/>
### Cas d'utilisation 2 : Recherche nourriture
#### Périmètre : 
     page d’accueil -> page sommaire -> page ajout nourriture 
#### Niveau : 
      But utilisateur
#### Acteurs principaux :
     Utilisateur 
#### Parties prenantes et intérêts :
     La nourriture existe déjà et l'utilisateur n'aura pas besoin de remplir tous les champs 
#### Préconditions :
     L'utilisateur doit être sur la page sommaire 
#### Garanties en cas de succès : 
     Les champs sont automatiquement remplis pour la nourriture entré
#### Cas nominal : 
     1. L'utilisateur clique sur Nourriture 
     2. L'utilisateur clique sur le repas de la journée qu'il vient de manger 
     3. L'utilisateur ajoute le nom de la nourriture 
     4. L'utilisateur clique sur la nourriture qui s'affiche
     5. L'utilisateur ajoute la quantité de portion consommé



 

## Maquettes
![accueil](https://i.imgur.com/BPjKJht.png)    
![sommaire](https://i.imgur.com/NfQMd2j.png)   
![nourriture](https://i.imgur.com/xB0Ikqf.png)
![nourriture-detaille](https://i.imgur.com/tY5qXeF.png)
![nourriture-detaille](https://i.imgur.com/tTZ3ulj.png)


## Liste des cas de tests
     * Tester que l'aliment a été ajouter
     * Tester que l'affichage de la page sommaire marche
     * Tester que le calcul des macronutriments marche
