# SOMMEIL

* **Clé** : ```sleep/date```
* **Valeur** : object JSON contenant la liste des sommeils de la journée
```json
[
    {
        "start": "2016-11-23T23:00:00-05:00",
        "end": "2016-11-24T07:00:00-05:00",
        "numberOfAwakenings": 2,
        "comment": "",
        "mood": 1
    },
    {
        "start": "2016-11-23T08:00:00-05:00",
        "end": "2016-11-24T09:00:00-05:00",
        "numberOfAwakenings": 0,
        "comment": "Grasse matinée",
        "mood": 1
    }
]
```


## HEURE DE DÉBUT DE SOMMEIL


* Nombre entier
* 4 caractères maximum entre 0000 et 2359
* L'heure de début doit etre plus petite que l'heure de fin si
  les deux sont de la même date
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ




## HEURE DE FIN DE SOMMEIL

* Nombre entier
* 4 caractères maximum entre 0000 et 2359
* L'heure de début doit être plus petite que l'heure de fin si
  les deux sont de la même date
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ


## DURÉE TOTALE DU SOMMEIL DANS LA JOURNÉE

* Temps en format (99:99)
* 5 caractères maximum
* La durée totale doit être entre 00:00 et 24:00
* Conservée 7 jours
* Donnée calculée
* Disponible dans la partie SOMMEIL SOMMAIRE



## NOMBRE DE RÉVEILS DANS UNE NUIT

* Nombre entier
* Doit être un nombre entier
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ


## COMMENTAIRES SUR LE SOMMEIL

* Texte
* Maximum 250 caractères
* Conservée 7 jours
* Donnée entrée
* Disponible seulement dans la partie SOMMEIL DÉTAILLÉ



## DURÉE MOYENNE DU SOMMEIL DES 7 DERNIERS JOURS

* Temps en format (99:99)
* 4 caractères maximum entre 0000 et 2359
* La durée totale doit être entre 00:00 et 24:00
* Conservée 1 jour
* Donnée calculée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ



## HUMEUR AU RÉVEIL

* Sélection d'émoticones
* 6 humeurs entre Super, De bonne humeur, Neutre, Grognon, Fatigué, Dépressif
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ

