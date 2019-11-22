Pour plus de détails, voir [ionic/README](https://github.com/strudelauxpommes/FitnessHabits/blob/master/ionic/README.md)

## Dépendances
- [Java JDK]
- [Ionic]
- [Android Studio]
- [Capacitor]

---
**REMARQUE**

Prenez garde de ne pas utiliser `sudo` lors d'une installation avec `npm` (ex.: problème de permissions). Lisez plus à ce propos ([Don’t Use `sudo` with `npm`]).  Une solution est d'installer Ionic en local, sans l'option -g, et d'utiliser des commandes de la forme `npx ionic` plutôt que `ionic`

---

## Installations
- Installez [Ionic].
- Installez toutes les dépendances du projet :
  ```sh  
  $ cd <ionic-project-directory>
  $ npm install
  ```

- Pour ajouter de nouvelles dépendances: 
  ``` 
  $ npm i --save moment
  $ npm i --save-dev jest
  ```
Plus d'infos: [npm install]
- Compilez le projet avec `npx ionic build`

### Exemple pour macOS/Linux : 
- Installer Nodejs :  
	Télécharger depuis https://nodejs.org/fr/ 
	(choisir la version LTS 12.13.0)  
- Installer Ionic CLI en local dans un dossier dédié :  
	`npm install ionic@5.4.6` (ou ionic@latest)  
- Créer le projet Ionic avec React et Capacitor  
	`npx ionic start fitnessHabits tabs --type=react --capacitor`  
	(tabs est un type d'app avec une toolbar en bas, peut être remplacé par autre chose)  
	Capacitor peut être ajouté par la suite avec ```npx ionic integrations enable capacitor```
### Exemple pour Windows : 
- Installer Nodejs :  
	Téléchargement depuis le lien https://nodejs.org/fr/ 
	(il est recommandé de choisir la version LTS pour assurer la meilleure compatibilité.)  
** Assurez-vous de lancer Node.js afin de lancer correctement les commandes suivantes depuis l'invite de commandes de windows **
- Installer Ionic CLI : 
	`npm install ionic` 
- Créer le projet Ionic avec React : 
	`npx ionic start fitnessHabits blank --type=react --capacitor`

## Lancement
- L'application peut être simulée avec [Android Studio]. Pour cela, il faudra configurer au préalable [Capacitor]. Dans le fichier `ionic/capacitor.config.json`, ajoutez la configuration suivante :
    ```json
    {
        "linuxAndroidStudioPath": "<path-to-your-android-studio>/bin/studio.sh"
    }    
    ```
---
**REMARQUE**

Pour les utilisateurs **Windows**, veuillez suivre le lien sur les [configurations de Capacitor]

---
## Utilisation de Capacitor 
Capacitor permet de regrouper l'application Web créé en HTML, CSS et JavaScript/typeScript dans des applications natives qui fonctionnent sous Android et iOS, des applications Desktop.
- Pour ajouter une plate-forme native à votre projet ionique : `ionic capacitor add <platform>`, Par exemple pour ajouter ios `ionic capacitor add ios`

- Mettez à jour les *plugins* de Capacitor : 
    ```sh
    $ npx cap update
    ```
- Lors de la première fois, générez le dossier **android** avec `npx cap add android` (après compilation)
- Si vous voulez **mettre à jour** le dossier android, suite à des **modifications**, lancez la commande `npx cap sync` pour mettre à jour votre build.
- Lancez la simulation avec `npx cap open android`. [Android Studio] se lancera et configurera automatiquement le projet android.
- Pour gagner du temps, `npx ionic cap run android` permet de mettre à jour le build et d'ouvrir AndroidStudio.
- Créez un [nouvel appareil virtuel] ou brancher votre téléphone Android (activer le mode debogage usb), puis lancez la simulation avec le bouton `play`.
- Si vous souhaité d'obtenir le fichier .apk, cliquer sur Build dans la barre du haut, Build Bundle(s)/APK(s) et ensuite Build APK(s). Un message d'avertissement apparaîtra ensuite à l'écran donnant le répertoire dans lequel se trouve le .apk.
- Dans ce cas, brancher votre téléphone à l'ordinateur et assurez-vous de le mettre en mode MTP (media transfert protocol), glissez le fichier .apk dans votre téléphone.
- Une fois le fichier .apk dans le téléphone, installer le programme et lancez-le.

### Lancement plus rapide pour développer : 
- Le cas échéant, lancez un serveur statique avec votre application dans le navigateur :
    ```sh
    npx ionic serve
    ```
- Aussi, il existe un app mobile **Ionic DevApp** permettant d'accéder au serveur statique sur le téléphone.
- Il faut télécharger l'app, se créer un compte et lancer le serveur avec : 
    ```sh
    npx ionic serve --devapp
    ```

## Tests
- Pour lancer les tests unitaires :
    ```sh
    $ npm test
    ```
- Allez au lien [watcher limit] si vous rencontrer une erreur du style :
    ```
    ENOSPC: System limit for number of file watchers reached, watch 'path/to/project'
    ```
- Pour générer un couverture de tests:
    ```sh
    $ npm test -- --coverage --watchAll=false
    ```
> Un rapport sera généré dans le répertoire: coverage/lcov-report/index.html

## Sommeil

Liens pour visualiser nos deux pages:

| url | Description |
| ------------- | ------------- |
|/sleep-summary | page de saisie des données |
| /sleep-detail | page pour afficher la liste des sommeils pour une journée |

#### Librairies & Dépendances
- [Moment] : librairie pour gérer, manipuler, valider et afficher les dates et heures en Javascript
- [Jest]: librairie que nous utilisons pour écrire nos tests unitaires et ui.
- [Collection.js]: librairie offrant une grande variété de structures de données. 
- [Ajv] : librairie pour valider nos différents JSON object

## Breuvage

Liens pour visualiser nos deux pages:

| url | Description |
| ------------- | ------------- |
|/breuvage-summary | page de saisie des données |
| /breuvage-detail | page pour afficher la liste des breuvages détaillés |

#### Librairies & Dépendances

On a pas encore utilisé de librairies jusqu'à maintenant.

## Nourriture

Liens pour visualiser nos deux pages:

| url | Description |
| ------------- | ------------- |
| /food-add | page pour saisir une nouvelle consommation d'aliment |
| /food-summary | page pour afficher la liste des aliments consommées pour une journée |


## Page d'accueil

Liens pour visualiser nos pages:

| url | Description |
| ------------- | ------------- |
| /home | page principale de l'application |

#### Librairies & Dépendances
[i18n-react](https://www.npmjs.com/package/i18n-react) : Plugin de npm permetant l'internationalisation des données

## Références
- [Java JDK]
- [Ionic]
- [Android Studio]
- [Capacitor]
- [configurations de Capacitor]
- [nouvel appareil virtuel]
- [watcher limit]
- [Don’t Use `sudo` with `npm`]
- [Moment]
- [Jest]
- [collection.js]
- [npm install]
- [Ajv]
- [JSON schema Homepage]
- [JSON online book]
- [JSON schema online tool]

[Java JDK]: https://www.oracle.com/technetwork/java/javase/downloads/index.html
[Ionic]: https://ionicframework.com/docs/installation/cli/
[Android Studio]: https://developer.android.com/studio/install
[Capacitor]: https://capacitor.ionicframework.com/docs/getting-started/with-ionic
[configurations de Capacitor]: https://capacitor.ionicframework.com/docs/basics/configuring-your-app/
[nouvel appareil virtuel]: https://developer.android.com/studio/run/managing-avds
[watcher limit]: https://github.com/gatsbyjs/gatsby/issues/11406#issuecomment-458769756
[Don’t Use `sudo` with `npm`]: https://medium.com/@ExplosionPills/dont-use-sudo-with-npm-still-66e609f5f92
[Moment]: https://momentjs.com/docs/
[Jest]: https://jestjs.io/docs/en/getting-started
[collection.js]: https://www.collectionsjs.com
[npm install]: https://docs.npmjs.com/cli/install
[Ajv]: https://www.npmjs.com/package/ajv
[JSON schema Homepage]: https://json-schema.org
[JSON online book]: https://json-schema.org/understanding-json-schema/index.html
[JSON schema online tool]: https://www.jsonschemavalidator.net