## Outils et librairies retenues
Pour les outils et librairies, voir la section [Guide du développeur](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur), section [Librairies & Dépendances](https://github.com/strudelauxpommes/FitnessHabits/wiki/Guide-du-développeur#librairies--dépendances)

## Exigences et besoins
Avoir les données modélisées selon [[Dictionnaire de données]] (voir la section [0-DAL](https://github.com/strudelauxpommes/FitnessHabits/wiki/Dictionnaire-de-donn%C3%A9es-%3A-Sch%C3%A9ma-g%C3%A9n%C3%A9ral-et-param%C3%A8tres-utilisateur#0---dal-data-access-layer))

## Dictionnaire des données 
Nous n'en avons pas pour cette fonctionnalité. 

## Cas d'utilisations
### Cas d'utilisation 1 - Supprimer les données
#### Périmètre : 
Système de suppression des données
#### Niveau : 
But utilisateur.
#### Acteurs principaux : 
Utilisateur de l'application.
#### Parties prenantes et intérêts : 
- Utilisateur de l'application : L'utilisateur souhaite supprimer ses données personnelles.
#### Préconditions : 
- L'application doit contenir des données.
#### Garanties en cas de succès : 
- Les données de l'utilisateur sont supprimées de l'application.
#### Cas nominal : 
1. L'acteur principal clique sur la fonctionnalité **Supprimer les données**.
2. L'acteur principal choisi la date sur l'option **Supprimer les données jusqu’à**.
3. L'acteur principal clique sur le bouton **Supprimer**.
4. L'application affiche un message de confirmation de suppression des données.
5. L'acteur principal confirme qu'il souhaite supprimer ses données.
6. L'application affiche un message de confirmation que les données jusqu'à la date saisie ont été supprimées.

#### Extensions :
- 2a. L'acteur principal ne change pas la date par défaut qui est inscrite (3 mois avant la date du jour) et clique immédiatement sur le bouton **Supprimer**.
- 2b. La date sélectionnée n'est pas valide.
    - 2b1. L'application affiche un message d'erreur spécifiant que la date est invalide et invite l'acteur principal à saisir une nouvelle date.
- 6a. La suppression de données n'est pas complétées.
    - 6a1. L'application affiche un message d'erreur à l'acteur principal et il est réinvité à essayer de nouveau une suppression de données.

#### Spécifications particulières :
Aucune.
#### Liste des variantes des données et des technologies : 
- Entrée : Clavier tactile d'un téléphone intelligent.
#### Fréquence d’occurrence : 
Zéro à quelques fois durant l'utilisation de l'application.
#### Divers :  
Aucun.
## Maquettes
![cover](https://imgur.com/8lX9Yk4)
![purge_0](https://imgur.com/XdJyyKa)
![purge_2](https://imgur.com/GjZUxA8)
![purge_3](https://imgur.com/HVdwLOG)
![purge_3_1](https://imgur.com/2xiDPye)
<blockquote class="imgur-embed-pub" lang="en" data-id="2xiDPye"><a href="https://imgur.com/2xiDPye">View post on imgur.com</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

## Liste des cas de tests
- Tester le cas d'utilisation (cas nominal et extensions) de suppression des données.
- Tester la suppression des données, avec aucune donnée dans l'application.
    - S'assurer que le module de suppression gère le fait qu'il n'y ait pas de données dans l'application.
- Tester la suppression des données, mais interrompre la suppression (batterie morte, fermer l'application).
    - S'assurer lors de la suppression que les données soient partiellement supprimées malgré une interruption matérielle ou humaine.