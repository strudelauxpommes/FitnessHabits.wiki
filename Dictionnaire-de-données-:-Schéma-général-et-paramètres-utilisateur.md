## 0 - DAL (Data Access Layer) 

La couche d'accès aux données (DAL) expose une interface simple entre l'application et le module de persistance des données. Les données sont représentées par des clés et des valeurs.

    Bien qu'aucune mesure actuelle n'impose le respect du format des clés et des valeurs, nous pouvons à tout moment exiger le respect de ces conditions.


### Valeurs

Les valeurs acceptent toutes les valeurs de  [JSON](https://json.org/) à l'exclusion des objets.

### Clés

Chaque clé doit contenir un espace de nom pour assurer l'unicité des noms. Les noms dépendent de chaque équipe, mais elles devraient suivre la convention suivante : `nom du module/nom pertinent pour la valeur`. Par exemple, les clés pour entreposer le nom et l'age de l'utilisateur sont `profil/nom` et `profil/age` respectivement.


### Objets imbriqués et exemple de persistance

Dans la section précédente, les valeurs imbriquées (objets) ne sont pas autorisées telles quelles dans la valeur. Toutefois, leur représentation en chaîne de caractères est autorisée (`JSON.stringfy(myObject)`).

Par exemple, la clé-valeur (la liste des repas devrait être prise des paramètres, ici ce n'est qu'un exemple) :
```
let key1 : string = "Repas/dejeuner"
let value1 : Repas =    {
                        "lipides": 30
                        "glucides":40
                        "protéines":20
                        "fibres":0
                    }

let key2 : string = "Repas/collation-am"
let value2 : Repas =  {
                        "lipides": 10
                        "glucides":0
                        "protéines":20
                        "fibres":0
                    }

```

Pourront se faire persister via `Dal` à la date active (par exemple "2019-11-23")
```
setValueByDate( key1,JSON.stringfy(value1), new Date("2019-11-23") )
setValueByDate( key2,JSON.stringfy(value2), new Date("2019-11-23") )
```

### Interface Dal
Voir la page [[Interface Dal]] pour plus d'exemples d'utilisation

## 1 - Paramètres

### Nom de l’utilisateur 
* À aller chercher dans la base de données de l’application **OU** entré par l’utilisateur (Requis)
* Format texte (String)
* 30 caractères maximum
* 1 caractère minimum
* **Clé** : ```profil/nom```

### Taille 
* À aller chercher dans la base de données **OU** entrée par l’utilisateur (Requis)
* Aller chercher dans la base de données de l’application l’unité de mesure choisie pour la taille (Requis)
* Format texte (String)
* À enregistrer dans la base de données (Requis)
* **Clé** : ```profil/taille```

### Date de naissance
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur (Requis)
* Aller chercher dans la base de données de l’application le format de date enregistré (Requis)
* Format texte (String)
* À enregistrer dans la base de données (Requis)
* **Clé** : ```profil/dateNaissance```

### Sexe
* À aller chercher dans la base de données de l’application **OU** entré par l’utilisateur (Requis)
* Format texte (String)
* Choix possibles: **Homme**, **Femme** ou **Autre**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```profil/sexe```

### Unité de mesure du poids
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* kg par défaut
* Format texte (String)
* Choix possibles: **lbs** ou **kg**
* Optionnel: L'utilisateur peut ajouter son pourcentage de gras (en %)
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/unitePoids```

### Unité de mesure de la glycémie
* À aller chercher dans la base de données **OU** entrée par l’utilisateur (Requis)
* mmol/L par défaut 
* Choix possibles: **mmol/L** ou **mg/dL**
* Format texte (String)
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/uniteGlycemie```

### Unité de mesure de la taille
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* cm par défaut
* Format texte (String)
* Choix possibles: **pi/po** ou **cm**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/uniteTaille```

### Unité de mesure des breuvages
* À aller chercher dans la base de données de l'application **OU** entrée par l'utilisateur
* mL par défaut
* Format texte (String)
* Choix possibles: **mL** ou **on**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/uniteBreuvages```

### Unité de mesure du total des breuvages d’une journée
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* mL par défaut
* Format texte (String)
* Choix possibles: **L**, **mL** ou **on**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/uniteTotalBreuvages```

### Unité de mesure de l’alcool
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* mL par défaut
* Format texte (String)
* Choix possibles: **mL** ou **on**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/uniteAlcool```

### Incrément de l'alcool
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* 1.0 par défaut
* Format décimal (double)
* Choix possibles: **1.0** ou **0.5**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/quantiteIncrementAlcool```

### Incrément des breuvages
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* 1.0 par défaut
* Format décimal (double)
* Choix possibles: **1.0** ou **0.5**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/quantiteIncrementBreuvages``

### Format de date
* À aller chercher dans la base de données de l’application **OU** entré par l’utilisateur
* Format texte (String)
* L'option "Selon la langue" est cochée par défaut. Le choix est donc en fonction de la langue enregistrée (trouvée dans la base de données de l’application).
* Si l’option choisie est un format _custom_, le format par défaut est AAAA-MM-JJ, mais il peut être modifié.
* Choix possibles: **AAAA-MM-JJ**, **JJ-MM-AAAA** ou **MM-JJ-AAAA**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/formatDate```

### Format de l'heure
* À aller chercher dans la base de données de l’application **OU** entré par l’utilisateur
* Format texte (String)
* Choix possibles: **12h** ou **24h**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/formatHeure```

### Langue
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* Anglais par défaut
* Format texte (String)
* Choix possibles: Anglais, **Français** ou **Espagnol**
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/langue```

### Liste de catégories de repas
* À aller chercher dans la base de données de l’application **OU** entrée par l’utilisateur
* Liste de format texte (String)
* Le **déjeuner**, la **collation AM**, le **dîner**, la **collation PM**, le **souper** et la **collation du soir** sont inclus dans la liste par défaut
* L’usager peut ajouter, modifier et supprimer des catégories de repas
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/listeRepas```

### Liste des humeurs
* À aller chercher dans la base de données de l'application **OU** entrée par l'utilisateur
* Liste de format texte (String)
* Les humeurs **Super**, **De bonne humeur**, **Neutre**, **Grognon**, **Fatigué** et **Dépressif** sont inclus dans la liste par défaut
* L'usager peut ajouter, modifier ou supprimer des humeurs
* À enregistrer dans la base de données (Requis)
* **Clé** : ```preferences/listeHumeurs```