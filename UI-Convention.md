### Claviers pour saisie de données:
- Entrée de chiffres (ex. quantités): clavier de calculatrice (voir [ici](https://stackoverflow.com/a/1121336/2332936))
- Entrée de texte (ex. libellés d'éléments): clavier Android de base (TBD)

### Taille des éléments graphiques:
- Les élément graphiques devraient avoir une hauteur de **24dp** ([Density Independant Pixel](https://developer.android.com/guide/practices/screens_support.html))
  - Exemple:
```
<Button
    android:id="@+id/b3"
    android:layout_width="match_parent"
    android:layout_height="24dp"
    android:padding="0dp"
    android:layout_margin="0dp"
    android:text="Bla bla bla 3"
    />
```
