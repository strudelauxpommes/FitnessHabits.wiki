# SOMMEIL


## HEURE DE DÉBUT DE SOMMEIL


* Nombre entier
* 4 caractères maximum entre 0000 et 2359
* L'heure de début doit etre plus petite que l'heure de fin si
  les deux sont de la même date
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ
* **Clé** : ```sleep/start```



## HEURE DE FIN DE SOMMEIL

* Nombre entier
* 4 caractères maximum entre 0000 et 2359
* L'heure de début doit être plus petite que l'heure de fin si
  les deux sont de la même date
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ
* **Clé** : ```sleep/end```

## DURÉE TOTALE DU SOMMEIL DANS LA JOURNÉE

* Temps en format (99:99)
* 5 caractères maximum
* La durée totale doit être entre 00:00 et 24:00
* Conservée 7 jours
* Donnée calculée
* Disponible dans la partie SOMMEIL SOMMAIRE
* **Clé** : ```sommeil/```


## NOMBRE DE RÉVEILS DANS UNE NUIT

* Nombre entier
* Doit être un nombre entier
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ
* **Clé** : ```sleep/numberOfInteruptions```

## COMMENTAIRES SUR LE SOMMEIL

* Texte
* Maximum 250 caractères
* Conservée 7 jours
* Donnée entrée
* Disponible seulement dans la partie SOMMEIL DÉTAILLÉ
* **Clé** : ```sleep/comment```


## DURÉE MOYENNE DU SOMMEIL DES 7 DERNIERS JOURS

* Temps en format (99:99)
* 4 caractères maximum entre 0000 et 2359
* La durée totale doit être entre 00:00 et 24:00
* Conservée 1 jour
* Donnée calculée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ
* **Clé** : ```sleep/```


## HUMEUR AU RÉVEIL

* Sélection d'émoticones
* 6 humeurs entre Super, De bonne humeur, Neutre, Grognon, Fatigué, Dépressif
* Conservée 7 jours
* Donnée entrée
* Disponible dans la partie SOMMEIL SOMMAIRE et SOMMEIL DÉTAILLÉ
* **Clé** : ```sleep/mood```
