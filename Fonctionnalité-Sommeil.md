## OUTILS ET LIBRAIRIES RETENUES

Pour les outils et librairies, voir la section Guide du développeur, section Librairies & Dépendances

## EXIGENCES ET BESOINS

## DICTIONNAIRE DE DONNÉES

Voir la section Sommeil dans la section Dictionnaire de données


## Cas d’utilisation

### CAS D’UTILISATION 1: ENTRER LES HEURES DE SOMMEIL

#### Périmètre: 
#### Niveau: 
- But utilisateur
#### Acteurs Principaux: 
- L’utilisateur
#### Parties prenantes et intérêts: 
- L’Utilisateur souhaite entrer ses données de sommeil
#### Preconditions:
- L’utilisateur a lancé l’application et il a des données à entrer
#### Garanties en cas de succès:
- Les données de sommeil sont ajouté à la liste de sommeil
#### Cas nominal:
1. L’acteur principal choisit la section sommeil
2. L’acteur principal entre l’heure de début
3. L’acteur principal entre l’heure de fin
4. L’acteur principal entre le nombre de réveils
5. L’acteur principal appui sur le bouton d’ajout
6. La nouvelle ligne de sommeil est ajouté à la liste
#### Extensions:
5a.  L’heure de début, l’heure de fin et/ou le nombre de réveils n’est pas valide
Un message d’erreur s’affiche, indiquant les champs n’étant pas valide

### CAS D’UTILISATION 2: MODIFIER HEURES DE SOMMEIL

#### Périmètre:
#### Niveau:
- But utilisateur
#### Acteurs Principaux:
- L’utilisateur
#### Parties prenantes et intérêts:
- L’utilisateur souhaite modifier des heures de sommeil entré précédemment
#### Preconditions:
- L’utilisateur a déjà entré des données de sommeil
#### Garanties en cas de succès:
- Les changements apportés aux données seront sauvegardés
#### Cas nominal:
1. L’acteur principal choisit la section sommeil
2. L’acteur principal appui sur le bouton SOMMEIL qui mène à la section Sommeil détaillé
3. L’acteur principal sélectionne la ligne de sommeil à modifier et la glisse vers la gauche
4. L’acteur principal appui sur le bouton de modification
5. L’acteur principal modifie les données d’heure de début, d’heure de fin et de nombre de réveils
6. L’acteur principal confirme ses modifications en appuyant sur le bouton AJOUTER
7. Les données sont modifiées dans la liste de sommeil
####Extensions:
6a. - L’heure de début, l’heure de fin et/ou le nombre de réveils n’est pas valide
Un message d’erreur s’affiche, indiquant les champs n’étant pas valide


### CAS D’UTILISATION 3: COMMENTER LE SOMMEIL

#### Périmètre:
#### Niveau:
- But utilisateur
#### Acteurs Principaux:
- L’utilisateur
#### Parties prenantes et intérêts:
- L’utilisateur souhaite commenter son sommeil
#### Preconditions:
- L’utilisateur a déjà entré ses données de sommeil
#### Garanties en cas de succès:
- Le commentaire est associé au cycle de sommeil
#### Cas nominal:
    1. L’acteur principal choisit la section sommeil
    2. L’acteur principal appuie sur la rubrique sommeil pour accéder au sommeil detaillé
    3. L’acteur principal sélectionne une entrée de sommeil de la liste
    4. L’acteur swipe vers la gauche sur l’entrée et appuie sur l'icône représentant info
    5. L’acteur écrit son commentaire dans l’espace dédié
    6. L’acteur appuie sur le bouton ajouter pour confirmer son commentaire

#### Extensions:

### CAS D’UTILISATION 4: CHOISIR HUMEUR AU RÉVEIL

#### Périmètre:
#### Niveau:
- But utilisateur
#### Acteurs Principaux:
- L’utilisateur
#### Parties prenantes et intérêts:
- L’utilisateur souhaite choisir son humeur de sommeil
#### Preconditions:
- L’utilisateur a déjà entré ses données de sommeil
#### Garanties en cas de succès:
- Un émoticône représentant l’humeur de l’utilisateur est associé a l’entrée de sommeil
#### Cas nominal:
    1. L’acteur principal choisit la section sommeil
    2. L’acteur principal appuie sur la rubrique sommeil pour accéder au sommeil detaillé
    3. L’acteur principal sélectionne une entrée de sommeil de la liste
    4. L’acteur swipe vers la gauche sur l’entrée et appuie sur l'icône représentant humeur
    5. L’acteur choisit son émoticône selon son humeur
    6. L’acteur confirme son choix en appuyant sur OK

## Extensions:

## Maquettes:

## Liste des cas de tests:

- Tester le cas nominal d'entrée des heures de sommeils
- Entrer des heures valides
- Entrer des heures non valides
- Entrer un nombre d’éveil valide/non valide
- Tester le cas nominal de modification des données de sommeil
- Entrer des heures valides
- Entrer des heures non valides
- Entrer un nombre d’éveil valide/non valide
- Tester le cas nominal pour commenter le sommeil
Vérifier que le commentaire est bien enregistré et associé à la bonne entrée de sommeil
Tester le cas nominal d’ajout de l’humeur du sommeil
Vérifier que l’humeur est bien enregistrée et associée à la bonne entrée de sommeil
