# Les grandes retrouvailles 2026 - Visionneuses haute résolution

Petit site statique des Bibliothèques de l'Université de Montréal qui présente, pour l'événement Les grandes retrouvailles 2026, trois documents patrimoniaux numérisés en très haute résolution. Chaque œuvre s'ouvre dans une visionneuse zoomable (OpenSeadragon) alimentée par des tuiles Deep Zoom (DZI).

## Œuvres présentées
Page	Œuvre	Images	Dimensions (px)
hore.html	Hore dive Virginis Marie (livre d'heures)	3 vues côte à côte	13 170 × 19 788 · 10 336 × 13 192 · 10 088 × 13 192
hippo.html	Hippocratis Cois	1 vue plein écran	15 536 × 24 484
carte-jobin.html	Carte de Montréal — André Jobin, 1834	1 vue plein écran	15 389 × 8 251

## Ajouter une œuvre
Générer les tuiles avec libvips (c'est l'outil qui a produit les tuiles actuelles, à partir de fichiers TIFF et PNG) :
bash
vips dzsave mon_image.tif images/mon_image --tile-size 512 --overlap 1 --suffix .jpeg

On obtient images/mon_image.dzi et images/mon_image_files/. La largeur et la hauteur se lisent dans le .dzi.

Créer la page en copiant hippo.html (vue unique) ou hore.html (plusieurs vues), puis adapter le titre, le chemin Url: "images/mon_image_files/" et les valeurs Width / Height.
Mettre à jour la navigation : ajouter un lien dans index.html et ajuster les liens Précédent / Suivant des pages voisines.
Incrémenter le paramètre ?v= si des fichiers déjà publiés ont changé.

Visionneuse : OpenSeadragon (licence BSD-3-Clause).
