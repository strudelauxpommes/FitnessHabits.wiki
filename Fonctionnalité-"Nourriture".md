## Outils et librairies retenues
Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins
Pour les exigences, voir  la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur).

## Dictionnaire des données 
Voir la section [Dictionnaire des données](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-données-:-Nourriture)


## Cas d'utilisations

### 1 - Ajouter nourriture 
#### Périmètre :  
     page d’accueil -> page sommaire -> page ajout nourriture 
#### Niveau : 
     But utilisateur
#### Acteurs principaux : 
     Utilisateur

#### Parties prenantes et intérêts :  
     L'utilisateur veut ajouter la nourriture qu'il vient de consommer
#### Préconditions : 
     - L'application doit être lancé
     - L'utilisateur doit être sur la page d'ajout de nourriture
     - L'aliment ne doit pas déjà exister dans la base de données
#### Garanties en cas de succès : 
    - La nourriture doit être enregistré dans la base de données 
    - La nourriture doit apparaître dans la page sommaire
    - La nourriture doit appraître dans la bonne section de repas
    - Les macronutriments ont les bonnes valeurs selon la quantité
    - Les macronutriments sont ajoutés à la consommation totale
#### Cas nominal : 
     1. L'utilisateur clique sur Nourriture 
     2. L'utilisateur clique sur le repas de la journée qu'il vient de manger 
     3. L'utilisateur entre le nom de la nourriture 
     4. L'utilisateur remplit les cases suivantes : taille de la portion, quantité de portion, quantité de glucides, quantité de protéines,  quantité de lipides
     6. L'utilisateur clique sur '+' pour valider l'entrée

#### Fréquence d'occurence :
     Plusieurs fois par jour, à chaque fois que l'utilisateur mange.

  
  
### 2 - Recherche nourriture
#### Périmètre : 
     page d’accueil -> page sommaire -> page ajout nourriture 
#### Niveau : 
      But utilisateur
#### Acteurs principaux :
     Utilisateur 
#### Parties prenantes et intérêts :
     L'utilisateur veut ajouter un aliment qu'il a déjà consommé
#### Préconditions :
     - L'utilisateur doit être sur la page d'ajout
     - L'aliment doit existé dans la base de données
#### Garanties en cas de succès : 
     Les champs des macronutriments sont automatiquement remplis pour la nourriture
#### Cas nominal : 
     1. L'utilisateur clique sur Nourriture 
     2. L'utilisateur clique sur le repas de la journée qu'il vient de manger 
     3. L'utilisateur entre le nom de la nourriture 
     4. L'utilisateur sélectionne la nourriture qui désire
     5. L'utilisateur entre la quantité de portion consommée
     6. L'utilisateur clique sur '+' pour valider l'entrée


### 3 - Bilan
#### Périmètre : 
     page d’accueil -> page sommaire -> page bilan 
#### Niveau : 
     But utilisateur
#### Acteurs principaux :
     Utilisateur 
#### Parties prenantes et intérêts :
     L'utilisateur peut consulter le bilan détaillé d'un nourriture
#### Préconditions :
     - L'utilisateur doit avoir ajouté la nourriture comme une consommation
#### Garanties en cas de succès : 
     Les macronutriments sont affichés pour la nourriture
#### Cas nominal : 
     1. L'utilisateur clique sur Nourriture 
     2. L'utilisateur sélectionne un aliment qu'il a consommé


## Maquettes
![accueil](https://i.imgur.com/BPjKJht.png)    
![sommaire](https://i.imgur.com/NfQMd2j.png)   
![nourriture](https://i.imgur.com/xB0Ikqf.png)
![nourriture-detaille](https://i.imgur.com/tY5qXeF.png)
![nourriture-detaille](https://i.imgur.com/tTZ3ulj.png)


## Liste des cas de tests
     * Tester que l'ajout d'un aliment fonctionne
       - l'aliment est ajouté dans la base de données
       - les macronutriments sont ajoutés dans la consommation totale de la journée
       - l'aliment apparaît dans la liste du repas choisi 
     * Tester que l'affichage de la page sommaire fonctionne
     * Tester que le calcul des macronutriments fonctionne
     * Tester que le bilan affiche les bonnes valeurs de macronutriments
