# Structure
Les donnés sont stockées dans une base de données SQLite. Pour les différentes sections de l'application il y aura une ou plusieurs tables pour stocker les données

L'accès aux données se fera par le biais de `repository` qui contiennent des méthodes d'accès aux différentes données possibles retournées sous forme de LiveData.

Cette donne peut ensuite être utilisé pour la vue. Au niveau du modèle-vue il est recommandé de découpler les données pour l'affichage. Exemple, convertir Activité (id, nom, qté) en 3 live data séparés pour l'affichage, découplant ainsi celui-ci des données.

Le repository permet aussi d'ajouter des données, il faut donc construire l'objet de données et l'envoyer en paramètre de méthode.

# Vue-Modèle
Au niveau du vue modèle, il est recommandé de découpler les LiveData en plusieurs autres exemple

```java
LiveData<List<String>> listActi = Transformations.map(activiteList,
                new Function<List<ActiviteData>, List<String>>() {
                    @Override
                    public List<String> apply(List<ActiviteData> listOfActivities) {
                        ArrayList<String> list = new ArrayList<>();
                        for (ActiviteData act : listOfActivities) {
                            list.add(act.getDate() + "  " + act.getActivite() + " " + act.getCategoryId());
                        }
                        return list;
                    }
                });
```

On peut aller chercher les paramètres de l'objet `ActiviteData` et les mapper dans une autres live data. Cependant, tant qu'une vue ne les observe pas, les données ne sont pas accessibles.

Pour afficher au niveau d'une vue, il faudrait aller chercher les données et les paramètres.

La vue devra se charger de faire la conversion des unités selon les paramètres (métrique, impérial) pour l'affichage et avant l'insertion.

# Vue
Voici un exemple d'utilisation d'une Liste de string comme LiveData au niveau de l'affichage.

```java
private void subscribeUiLoans() {
        viewModel.getListOfCategories().observe(this, fruitlist -> {
            // update UI
            ArrayAdapter<String> adapter = new ArrayAdapter<>(this,
                    android.R.layout.simple_list_item_1, android.R.id.text1, fruitlist);
            // Assign adapter to ListView
            listView.setAdapter(adapter);
        });
}
```

La liste est observée et les changements mettent a jour l'interface utilisateur.