# Activités

## Nom
* Une chaîne de caractère (String).
* Une taille 1 à 30 caractères.

## Durée de l'activité
* Un nombre entier (Integer).
* Une valeur plus grande ou égale à 1 (en minutes).

## Intensité de l'activité.
* Un nombre entier (Integer).
* Une valeur entre 0 et 10.

## Commentaires
* Une chaîne de caractère (String).
* Une taille 0 à 250 caractères.

## Date
* Objet avec trois attributs de type nombre entier (Integer).
* Se référer au dictionnaire de donnée du module [Changement de date](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Changement-de-date).

## Exemple de l'objet "Activités" en JSON

```
{
    "nom": "Jogging",
    "duréeActivité": 30,
    "intensitéActivité": 5,
    "Commentaires": "Ralentissement en fin de parcours",
    "date": {
         "année": 2019,
         "mois": 8,
         "jour": 16
      }
}
```