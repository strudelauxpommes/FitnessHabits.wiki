## Structure
### Alcool
* nom alcool
* date
* est favoris
* quantité pour une portion
* quantité consommée

### Paramètres
* unité de mesure
* incrément
* nombre maximum de favoris

## Cas d'utilisation
### (Read) Affichage de la page sommaire (pour une journée donnée, ordonnée en ordre alphabétique)
* **Besoin pour début itération 2**
* Tous les alcool favoris (nom, quantité pour une portion, quantité consommée)
* Quantité d'alcool bu dans la journée (favoris et non favoris)
* Quantité total d'alcool consomée durant les 7 derniers jours (tout alcool, le 7 jours étant le jour en cours)
* Unité de mesure
* Incrément

### (Read) Affichage de la page détaillée (pour une journée donnée, ordonnée en ordre alphabétique)
* **Besoin pour début itération 2**
* Tous les alcool favoris et non favoris (nom, quantité pour une portion, quantité consommée, est favoris)
* Quantité d'alcool bu dans la journée
* Quantité total d'alcool consomée durant les 7 derniers jours (tout alcool, le 7 jours étant le jour en cours)
* Unité de mesure
* Incrément

### (Write) Modification la quantité consommée pour un alcool
* **Besoin pour début itération 2**
* quantité consommée

### (Read & Write) Toggle le statut est favoris
* **Besoin pour début itération 3**
* Est favoris

### (Write) Création d'un alcool
* **Besoin pour début itération 3**
* nom alcool
* est favoris
* quantité pour une portion

### (Write) Modification d'un alcool
* **Besoin pour début itération 4**
* nom alcool
* est favoris
* quantité pour une portion

