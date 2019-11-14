

## 1- Paramètre
### Nom de l’utilisateur 
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur (Requis)
format texte
30 caractères max
1 caractère min

### Taille 
à aller chercher dans la base de données OU entrée par l’utilisateur (Requis)
aller chercher dans la base de données de l’application l’unité de mesure choisie (Requis)
texte (String)
à enregistrer dans la base de données (Requis)

### Date de naissance
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur (Requis)
texte (String)
aller chercher dans la base de données de l’application le format de date enregistré (Requis)
à enregistrer dans la base de données (Requis)

### Sexe
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur (Requis)
texte (String)
Choix possibles: Homme, Femme, Autre
à enregistrer dans la base de données (Requis)


### Unité de mesure du poids
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur, kg par défaut
texte (String)
Choix possibles: lbs, kg
à enregistrer dans la base de données (Requis)


### Unité de mesure de la taille
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur, cm par défaut
texte (String)
Choix possibles: pi/po, cm
à enregistrer dans la base de données (Requis)

### Unité de mesure du total des breuvages d’une journée
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur, ml par défaut
texte (String)
Choix possibles: l, ml, on
à enregistrer dans la base de données (Requis)

### Unité de mesure de l’alcool
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur, ml par défaut
texte (String)
Choix possibles: ml, on
à enregistrer dans la base de données (Requis)

### Format de date
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur
texte (String)
par défaut, l’option “Selon la langue” est cochée. Le choix se fait alors selon la langue enregistrée trouvée dans la base de données de l’application
si l’option choisie est un format customisé, le format par défaut est AAAA-MM-JJ, mais est modifiable
Choix possibles: AAAA-MM-JJ, JJ-MM-AAAA, MM-JJ-AAAA
à enregistrer dans la base de données (Requis)

### Langue
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur
par défaut l’option Anglais est choisie
texte (String)
Choix possibles: Anglais, Français, Espagnol
à enregistrer dans la base de données (Requis)

### Liste de repas
à aller chercher dans la base de données de l’application OU entrée par l’utilisateur
Liste de textes (String)
par défaut, le déjeuner, la collation AM, dîner, la collation PM, le souper et la collation du soir sont inclus dans la liste
l’usager peut ajouter et supprimer des repas
l’usager peut rajouter des repas personnalisés à la liste
à enregistrer dans la base de données (Requis)
