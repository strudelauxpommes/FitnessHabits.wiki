# ALCOOL 

## QUANTITÉ TOTALE DE CONSOMMATIONS DE LA SEMAINE (7 DERNIERS JOURS)
* Nombre réel double
* Doit être plus grand ou égal à 0
* Disponible sur les pages ALCOOL SOMMAIRE et ALCOOL DÉTAILLÉ
* **Clé:** `alcohol/week`

## QUANTITÉ TOTALE DE CONSOMMATIONS DE LA JOURNÉE
* Nombre réel double
* Doit être plus grand ou égal à 0
* Disponible sur les pages ALCOOL SOMMAIRE et ALCOOL DÉTAILLÉ
* **Clé:** `alcohol/day`

## INCRÉMENT DE CONSOMMATION POUR UN ALCOOL
* Nombre réel double
* Possibilités: 1 ou 0,5
* **Clé:** `alcohol/increment`

## NOMBRE MAXIMAL DE FAVORIS
* Nombre entier
* Égal à 3 
* **Clé:** `alcohol/maxFavorites`

## COMMENTAIRE ALCOOL DÉTAILLÉ
* Texte
* Max 250 caractères
* Donnée entrée par l'utilisateur
* Disponible seulement sur la page ALCOOL DÉTAILLÉ
* **Clé:** `alcohol/comment`

## UNITÉ DE MESURE DE L'ALCOOL
* String
* Possibilités: ml ou oz
* **Clé:** `alcohol/uniteAlcohol`

## ALCOOL
* **Clé:** `"alcohol/date"`
* **Valeur:** Objet Alcool
```
               { 
                  "name": "vin rouge", 
                  "volumePerBeverage": 415, 
                  "numberOfBeverages": 1.5, 
                  "isFavorite": true,
                  "date": "2019-11-23"
                }
```

### NOM DE L'ALCOOL
* String
* **Clé:** `alcohol/date/name`

### VOLUME POUR UNE CONSOMMATION
* Nombre entier
* Cette donnée doit être plus grande que 0
* **Clé:** `alcohol/date/volumePerBeverage`

### NOMBRE DE CONSOMMATIONS 
* Nombre réel double
* Cette donnée doit être plus grande ou égale à 0
* **Clé:** `alcohol/date/numberOfBeverages`

### FLAG _isFavorite_
* Booléen
* **Clé:** `alcohol/date/isFavorite`

### Date
* Objet Date
* **Clé:** `alcohol/date/date`



