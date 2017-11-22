# Emplacement des préférences utilisateur

Après la rencontre entre Sylvie Trudel et l'équipe Muffins le 14 novembre, voici ce qui a été décidé au sujet de l'emplacement des préférences utilisateurs:

## Préférences gérées dans le module Préférences:

### Section Profil de l'utilisateur

* Le nom de l'utilisateur (30 char)
* la taille de l'utilisateur
* Sa date de naissance (AAAA-MM-JJ: les 3 champs pourraient être distincts à la saisie bien que le PO ait une préférence pour un seul champ ex. aaaammjj à la saisie mais AAAA-MM-JJ à l'affichage)
* Son sexe (H, F, autre)

### Section préférences de l'application

* l'unité pour la taille de l'utilisateur (cm ou pi.po)
* l'unité pour le poids de l'utilisateur (kg ou lbs)
* l'unité pour l'affichage de chaque boisson alcoolisée (ml ou oz)
* l'unité pour l'affichage de chaque breuvage (ml ou oz)
* l'unité pour l'affichage du total des breuvages (L ou oz)
* le coefficient multiplicateur pour l'incrément/décrément des portions pour: les boissons alcoolisées (0,5 ou 1)
* le coefficient multiplicateur pour l'incrément/décrément des portions pour: les boissons non-alcoolisées (0,5 ou 1)
* le coefficient multiplicateur pour l'incrément/décrément des portions pour: les aliments (0,5 ou 1)
* la gestion (ajout, modif, suppression) de la liste des repas durant la journée (ex: déjeuner, snack du matin, dîner, etc...)
* l'heure à laquelle l'application passe automatiquement à la journée suivante


## Préférences qui doivent être gérées dans les pages détaillées des autres modules:

### Module Activités physiques

* L'intensité des activités physiques ne se ferait plus par une lettre, mais par une valeur sur une échelle de 1 à 10, à l'aide par exemple d'un petit slider pour rendre ça plus facile et flexible (C'est une proposition qui peut faire l'objet d'une re-discussion entre l'équipe dédiée et Sylvie)
* La gestion (ajout, modif, suppression) de la liste des activités physiques, incluant le nom (15 char), l'intensité (ex: slider), un checkbox Favori (3 favoris max).

### Module Nourriture

* La gestion (ajout, modif, suppression) de la liste des catégories d'aliments (ex: Protéines, Glucides, etc...) (associant chaque catégorie d'aliment à une icône parmi un choix varié d'icônes)

### Module Boissons non-alcoolisées

* La gestion (ajout, modif, suppression) de la liste des boissons non-alcoolisées, incluant: nom, quantité et checkbox Favori.

### Module Boissons alcoolisées

* La gestion (ajout, modif, suppression) de la liste des boissons alcoolisées, incluant: nom, quantité et checkbox Favori.
