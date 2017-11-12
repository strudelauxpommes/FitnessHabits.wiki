# MVVM

L'architecture choisit se nomme MVVM (`Modèle`, `Vue` et `Vue-Modèle`). Elle permet une bonne séparation entre la couche graphique et la couche de données.

## La base

### Modèle
Le `Modèle` représente les données (couche de données). Un exemple de `Modèle` serait un profil utilisateur. Le modèle contient la logique d'affaire au niveau des données.

### Vue-Modèle
Le `Vue-Modèle` représente le modèle requis pour afficher une vue, ainsi que ses actions/intéractions possible. Un exemple serait une classe ayant le nom complet de l'utilisateur, sa photo de profile et 2 actions pour pouvoir les changer. Un `Vue-Modèle` utilise un `Modèle` pour se créer et met à jour le `Modèle` en question. C'est le pont qui lie le `Modèle` à la `Vue` en s'assurant que la `Vue` n'ait pas de référence au `Modèle` et vice-versa. Le Vue-Modèle contient la logique d'affaire relative à la vue (mais pas aux données).

### Vue
La `Vue` est simplement la représentation graphique qui utilise les informations d'un `Vue-Modèle` pour se remplir. La vue ne devrait pas contenir de logique autre que la logique que la logique d'affichage.

## Implémentation: Architecture Components par Google

Google à publié un guide d'architecture du style `MVVM` (et des librairies pour faciliter l'implémentation) pour le développement d'application mobile.
https://developer.android.com/topic/libraries/architecture/index.html

Le principe de l'architecture est simple: simplifier la persistance tout en évitant les problèmes fréquents. Il existe 3 librairies principales à cette architecture: Room Persistance, ViewModel and LiveData.

La branche (architecture-components)[https://github.com/strudelauxpommes/FitnessHabits/tree/architecture-component-demo] contient un projet d'exemple d'utilisation des librairies.

### Composants principaux

#### LiveData

La librairie [LiveData](https://developer.android.com/topic/libraries/architecture/livedata.html) est une structure de donnée qui averti lorsqu'elle est modifiée. C'est une base utilisé par les deux autres librairies pour faciliter la transition des données. Un `LiveData` peut être observé et chaque fois qu'il change, les observateurs reçoivent la nouvelle valeur. Cela permet notamment à la vue d'être automatiquement mise à jour lorsqu'une donnée qui l'intéresse change.

#### Room Persistance Library
[Room](https://developer.android.com/topic/libraries/architecture/room.html) est la nouvelle librarie de persistance de données. Elle permet de simplifier la création de base de données ainsi que de fournir les données dans des `LiveData`. Cela permet d'observer ces `LiveData`s et de recevoir une nouvelle valeur chaque fois que la base de données est modifié et que la valeur change. Une fois qu'une vue utilise un `LiveData`, la vue n'a pas besoin de savoir d'où ce `LiveData` provient car il sera automatiquement mit à jour.

#### ViewModel

Le [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel.html) est une classe qui vise à simplifier la gestion des vues et des modèles. Il s'agit d'une abstraction où le modèle est transformé en `LiveData` utile à la `Vue` et où les actions de la `Vue` sont transmise au `Modèle` pour être sauvegardé (ou tout autre actions nécessaire).

### Composants secondaire

#### Repository

Le Repository est une classe suggérée dans le [guide d'Architecture Component](https://developer.android.com/topic/libraries/architecture/guide.html). Il s'agit d'une abstraction de la couche de donnée où son rôle est de s'occuper de fournir et de sauvegarder les données et ce peu importe la source des données. On le fournit au `ViewModel` et il reçoit les mises-à-jour fournit par les `ViewModel`. Normalement, on fournit un Repository par modèle/entité mais on peut également groupé plusieurs modèles dans le même Repository si cela a du sens.

### Séparation des préocupations (Separation of Concern)

#### Composants graphiques

Les équipes ayant des composant visuels à réaliser auront la responsabilité de fournir les vues et `ViewModel`s associés. Il devront donc pouvoir prendre un ou des `Repository` et les transformer en données utiles pour leur vues ainsi que de mettre à jour les données basé sur les actions de l'utilisateur.

#### Couche de données

L'équipe en charge de la couche de données sera responsable de fournir les `Repository`. Cela dit, ils devront également préparer le nécessaire pour pouvoir les fournir tel que créer les modèles/entités, les Dao et la base de données.