# Afficher les valeurs des clés
## A propos du champ `hstore_to_json`
Les champs virtuels, sous QGIS, permettent de visualiser des données calculées depuis un ou plusieurs champs OSM.

Par exemple, les tags / valeurs / clés sont stockés dans un champ appelé `hstore_to_json`.

C'est un champ de type JSON, et on accède aux valeurs des clés de cette façon :

	hstore_to_json['<ma_clé>']

## Valeur source production d'énergie
Ici, nous souhaiterons afficher la source d'énergie produite pour la donnée Production d'énergie

Pour afficher la valeur d'une clé dans un champ virtuel, procédez comme suit :
- Aller dans propriétés de la couche > Champ
- Ajouter un champ virtuel de type texte, de nom `v_generator_source`. Le préfixe `v_` est juste une convention d'écriture permettant de différencier les champs natifs de la table des champs calculés
- Mettre l'expression `hstore_to_json['generator:source']`
- Valider. Le champ `v_generator_source` est créé.
- Aller sur la couche, puis aller dans `Couche > Ouvrir la table d'attributs`