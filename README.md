# Tableau de bord RMS BATIMENT (version web)

Les pages publiées ne contiennent pas les données des dossiers. Après connexion, `index.html` charge les données depuis Firestore. La page `microsoft.html` utilise Microsoft et OneDrive. Les deux utilisent `modele.html`.

Le robot BC génère les trois fichiers avec `tableau.ecrire_web()`. Toute modification des pages doit aussi être faite dans `tableau.py` pour être conservée à la prochaine publication.
