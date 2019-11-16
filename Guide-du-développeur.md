Pour plus de détails, voir [ionic/README](https://github.com/strudelauxpommes/FitnessHabits/blob/master/ionic/README.md)

## Dépendances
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
- Lancez la simulation avec `npx cap open android`. [Android Studio] se lancera et configurera automatiquement le projet android.
- Créez un [nouvel appareil virtuel], puis lancez la simulation avec le bouton `play`.
- Le cas échéant, lancez un serveur statique avec votre application dans le navigateur :
    ```sh
    $ serve -s build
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

## Références
- [Ionic]
- [Android Studio]
- [Capacitor]
- [configurations de Capacitor]
- Comment ajouter un [nouvel appareil virtuel] dans [Android Studio]
- Article [watcher limit]
- Article [Don’t Use `sudo` with `npm`]

[Ionic]: https://ionicframework.com/docs/installation/cli/
[Android Studio]: https://developer.android.com/studio/install
[Capacitor]: https://capacitor.ionicframework.com/docs/getting-started/with-ionic
[configurations de Capacitor]: https://capacitor.ionicframework.com/docs/basics/configuring-your-app/
[nouvel appareil virtuel]: https://developer.android.com/studio/run/managing-avds
[watcher limit]: https://github.com/gatsbyjs/gatsby/issues/11406#issuecomment-458769756
[Don’t Use `sudo` with `npm`]: https://medium.com/@ExplosionPills/dont-use-sudo-with-npm-still-66e609f5f92