Pour plus de détails, voir [ionic/README](https://github.com/strudelauxpommes/FitnessHabits/blob/master/ionic/README.md)

## Dépendances
- [Java JDK]
- [Ionic]
- [Android Studio]
- [Capacitor]

---
**REMARQUE**

Prenez garde de ne pas utiliser `sudo` lors d'une installation avec `npm` (ex.: problème de permissions). Lisez plus à ce propos ([Don’t Use `sudo` with `npm`]).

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
- Compilez le projet avec `Ionic build`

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
- Mettez à jour les *plugins* de Capacitor : 
    ```sh
    $ npx cap update
    ```
- Si vous voulez **mettre à jour** le dossier android, suite à des **modifications**, lancez la commande `npx cap sync` pour mettre à jour votre build.
- Lancez la simulation avec `npx cap open android`. [Android Studio] se lancera et configurera automatiquement le projet android.
- Créez un [nouvel appareil virtuel], puis lancez la simulation avec le bouton `play`.
- Le cas échéant, lancez un serveur statique avec votre application dans le navigateur :
    ```sh
    $ serve -s build
    ```
    ```sh
    $ ionic serve

    ```
- Afin d'obtenir le fichier .apk, cliquer sur Build dans la barre du haut, Build Bundle(s)/APK(s) et ensuite Build APK(s). Un message d'avertissement apparaîtra ensuite à l'écran donnant le répertoire dans lequel se trouve le .apk.
- Brancher votre téléphone à l'ordinateur et assurez-vous de le mettre en mode MTP (media transfert protocol), glissez le fichier .apk dans votre téléphone.
- Une fois le fichier .apk dans le téléphone, installer le programme et lancez le.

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
    $ npm test -- --coverage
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


## Références
- [Ionic]
- [Android Studio]
- [Capacitor]
- [configurations de Capacitor]
- Comment ajouter un [nouvel appareil virtuel] dans [Android Studio]
- Article [watcher limit]
- Article [Don’t Use `sudo` with `npm`]
- [Json schema Homepage]
- A comprehensive online book: [JSON online book] + [JSON schema online tool]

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