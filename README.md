# Scène de Réalité Virtuelle

## Description du projet
Ce projet s'inscrit dans le cadre du cours de "Réalité Virtuelle" du semestre d'automne 2026, donné par Isaac Pante, à l'Université de Lausanne. Nous avions pour but de réaliser une scène de réalité virtuelle, à partir de la bibliothèque [A-Frame](https://aframe.io/).

Dans ce but, j'ai créé une simulation dans une cabine de bateau. Inspirée brièvement par le jeu "The Fisherman's Tale", et de son univers autour de la mer, j'ai réalisé une simple cabine avec quelques interactions. Afin de ne pas alourdir la taille du fichier, ralentissant son chargement, la pièce n'a pas trop été chargée en objets. 

## Description du processus de création
Les modèles 3D pesant plus lourds dans le fichier, j'ai essayé de privilégier la construction d'objets/meubles en assemblant des formes primitives, les modelisant pour atteindre le résultat escompté.

Dans le dossier *assets*, vous trouverez les différents objets 3D utilisés, accompagnés d'images servant pour texturiser les formes, et les fichiers audios pour ambiencer la scène. Tous ce qui ne vient pas d'[A-Frame](https://aframe.io/), est libre de droits et gratuit. Les sites externes utilisés furent : 

* modèles 3D [Sketchfab](https://skfb.ly), 
* images textures [Magnific](https://www.magnific.com), 
* sons [Pixabay](https://pixabay.com).
* tableaux de peinture [Unsplash](https://unsplash.com/fr/)

Attribution des crédits:

* sol_plancher -- <a href="https://www.magnific.com">designed by dotstudio - Magnific.com</a>
* ciel_360 -- <a href="https://www.magnific.com">designed by Mateus Andre - Magnific.com</a>
* bed "Bed" -- <a-href="https://skfb.ly/6Un8t">"Bed" by Maxmalow is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).</a>
* globe_carte -- <a href="https://www.magnific.com">designed by pikisuperstar - Magnific.com</a> 
* antique_office_desk -- "Antique Office Desk" (https://skfb.ly/oD9nU) by Mkky is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* antique_book collection -- "Antique Book Collection" (https://skfb.ly/pQ9MB) by mana5677 is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* inking_tools -- "Inking Tools" (https://skfb.ly/6AEIo) by Mathieu Vaillancourt is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* flying_fish -- "flying fish "Tobiuo"" (https://skfb.ly/oCNzy) by brio_blender is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* close-up-ceramic-texture-surface -- <a href="https://www.magnific.com">designed by Freepik - Magnific.com</a>
* walnut-wood-textured-design-bakcground -- <a href="https://www.magnific.com">designed by rawpixel.com - Magnific.com</a>
* medieval_sword -- "medieval sword" () by LowSeb is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* vintage_antique_gramophone "Vintage Antique Gramophone" (https://skfb.ly/pQqJN) by mana5677 is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* bateau_scene -- https://unsplash.com/fr/photos/voilier-marron-et-blanc-sur-la-peinture-de-mer-TjegK_z-0j8
* mer_scene -- https://unsplash.com/fr/photos/une-peinture-dun-bateau-dans-une-mer-orageuse-g-DSjyFFcXE
* carpet -- <a href="https://www.magnific.com">designed by kues1 - Magnific.com</a>
* old_lantern_game_ready_asset -- "Old Lantern (game ready asset)" (https://skfb.ly/oOrQL) by Aparicio Silva 3D is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* porte_de_cave -- "Porte de Cave" (https://skfb.ly/pD69K) by Antoine is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
* music -- Music by <a href="https://pixabay.com/users/chrisdjyogi-52620970/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=439240">Chris</a> from <a href="https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=439240">Pixabay</a>
* ambient -- Sound Effect by <a href="https://pixabay.com/users/jmalraux2022-29947916/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=120186">Jean malraux melono</a> from <a href="https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=120186">Pixabay</a>
* coffre -- <a href="https://www.magnific.com">designed by Freepik - Magnific.com</a>

En ce qui concerne les interactions, j'ai établit trois interactions. Dans un premier temps, il est possible d'ouvrir et fermer un coffre. Bien qu'il n'y ait rien dedans, une impression de profondeur a été faite. Il s'agit donc d'un coffre vide. Au centre-avant de la pièce se trouve un globe. Par une fonction de click, le joueur a la possibilité de faire tourner la sphère du globe. Et finalement, il est possible d'activer le gramophone, au niveau en cliquant dessus, pour activer ou désactiver de la musique.

De manière générale, il n'est pas possible de sortir de la pièce, si ce n'est au bout de la cabine. Étant donné que le fond de la pièce est en forme arrondie, je n'ai pas encore pu établir une limite de la même forme. Les frontières invisibles sont donc de la forme d'un rectangle. Il me manque aussi d'établir des limites avec les meubles principaux, pour éviter que la personne portant le casque les traverse.
