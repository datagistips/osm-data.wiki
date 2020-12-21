# Documentation des styles

## Production d'énergie
- Clic droit > Propriétés de la couche > Styles
- Se mettre en mode cluster
- Puis catégorisé
- Choisir l'expression suivante pour la classification

		hstore_to_json['generator:source']
- Choisir les symboles SVGs issus de [la page wiki OSM generator:source](https://wiki.openstreetmap.org/wiki/Key:generator:source)
- Par exemple, pour `wind`, appliquer le symbole SVG [https://wiki.openstreetmap.org/w/images/0/03/2020_stBN_powergensource_wind.svg](https://wiki.openstreetmap.org/w/images/0/03/2020_stBN_powergensource_wind.svg)

## Lampadaires

> Todo :
>
> Transparence

Nous utilisons 4 quarts de cercle qui nous permettront de visualiser l'orientation de l'éclairage

### Rotation des symboles et orientation de l'éclairage
L'orientation est comprise dans la clé/valeur `light:direction`

La taille du quart de cercle nous permet de le cacher ou le rendre visible.

S'il est de taille 5, il sera visible. Si de taille 0, caché.

Par exemple, pour le quart de cercle haut droit (de midi à 15h), soit des angles allant de 0 à 90°, nous avons la formule suivante :

	with_variable(
		'direction',
		"hstore_to_json"['light:direction'],
		if(
			array_length(
				array_filter(
					string_to_array(@direction, ';'),
					(@element >=0 and @element <= 90)
					or
					(@element LIKE '%E%' or @element LIKE '%N%')
				)
			) > 0,
			7,
			0
		)
	)

> On aurait pu améliorer le style en utilisant des huitièmes de cercle ou des générateurs de géométrie. 

### Couleur de fond et couleur de l'éclairage
La couleur est comprise dans la clé/valeur `light:colour`

Dans le paramètre de couleur, on met juste l'expression :

	hstore_to_json['light:colour']

## Poteaux électriques

### Mode

    Cluster > Ensemble de règles


### Couleur de fond du cercle et âge
Pour avoir ceux qu'il y a moins d'une semaine :

	round(
		day(
			age(
				now(), 
				to_datetime(
					replace(
						replace(
							hstore_to_json['osm_timestamp'], 'T', ' '),
	'Z', ''
					)
				)
			)
		)
	) <= 7

### Bordure du cercle et matériau
	case
	when hstore_to_json['material']='wood' then 'brown'
	when hstore_to_json['material']='metal' then color_rgb(100, 100, 100)
	when hstore_to_json['material']='stone' then 'orange'
	when hstore_to_json['material']='metal' then color_rgb(100, 100, 100)
	when hstore_to_json['material'] like '%concret%' then color_rgb(20, 20, 20)
	else 'black'
	end

### Etiquettes
	with_variable(
		'age',
		floor(
			day(
				age(
					now(), 
					to_datetime(
						replace(
							replace(
								hstore_to_json['osm_timestamp'], 						'T', ' '),
						'Z', ''
						)
					)
				)
			)
		), 
		case 
		when @age > 7 and (hstore_to_json['operator'] is not null or hstore_to_json['name'] is not null) 
		then 
		format(
			'%1 %2', 
			coalesce(hstore_to_json['operator'], ''), 
			coalesce(hstore_to_json['name'], '')
		)
		--when @age = 0 then 'Ajout aujourd\'hui'
		--when @age = 1 then 'Ajout hier'
		--when @age = 2 then 'Ajout avant-hier'
		when @age <= 7 then 
		format(
		'%1 %2%3Ajout : %4 %5', 
		coalesce(hstore_to_json['operator'], ''), 
		coalesce(hstore_to_json['name'], ''),
		if(hstore_to_json['operator'] is null and hstore_to_json['operator'] is null, '', '\n'),
		@age,
		if(@age=1, 'jour', 'jours'))
		end
	)

## Vignobles

### Contour
	case when hstore_to_json['organic']='yes' then 'green' else 'black' end

### Orientation des lignes
	with_variable(
		'orientation',
		to_int(hstore_to_json['vine_row_orientation']),
		coalesce(@orientation, 45)
	)