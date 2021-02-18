Welcome to the AllForOne wiki!

# Liste des choses à faire :

### FancyTree
- Pointer l'arborescence FancyTree vers CKEditor
- Mettre le clic droit pour creer/supp/modif les répertoires et fichier (et si OK supprimer le tableau des boutons au dessus de FancyTree)
- Mettre le drag et drop pour s'organiser facilement
- Fixé le volet en haut pour quand on utilise l'ascenseur 
- ~cacher la barre de l'ascenseur mais garder sa fonction~ 2021/01/24
- Donner le choix de collapse ou pas de l'arbre à l'user
- ~Empécher la création d'un sous-dossier à partir d'un fichier~ 2021/01/24

### ElFinder
- Par rapport au document ouvert (on connait le chemin) comment organiser les documents qu'on insert ?
- Mettre des restrictions
- voir pour le probleme de sauvegarde profil user (taille fenetre, langue)
- mettre les liens des documents et images en https

### PHP
- Faire les sessions
- modifier `load_tree_folder.php` pour construire l'arbre avec l'user connecté et la team choisi
- déplacer le fichier `load_tree_folder.php` dans le dossier `admin`
- Bug `load_tree_folder.php` dans `data-content` mets uniquement le dernier nom du loop

### CK Editor
- Mettre le nom de l'image en commentaire ou autre pour avoir un lien entre CK et ElFinder

### JS/CSS/HTML
- Faire une page de login
- Faire une page admin
- Faire une page config user
- ~redessiner l'épee en svg comme un trait dans un tableau en 3 parties pour que ça s'adapte en nombre de caracteres~
    > non fait, j'ai préféré mettre le texte plus lisible avec un style CSS, aucun probléme avec la longeur du texte
- Mettre le texte en variable pour la traduction 
- traduire en anglais
- CodeBox de CKE mettre en Consolas en gras et un taille de texte un peu plus petit
- Faire des message box avec boutons pour les erreurs, les suppressions
- refaire le code CSS avec la méthode SASS-SMACSS

### Sécurité
- Vérifier tous les insert POST
- Crypter les fichiers sur le serveur
- controler que je sois bien en HTTPS
- sniffer le traffic de mon site pour contrôle
- Etre vigilant sur les requetes JS 

### réflexion
- utiliser AJAX pour changer le contenu de CK Editor sans recharger la page (https://forum.alsacreations.com/topic-5-43949-1-Changer-le-contenu-dune-page-sans-la-recharger.html)
- FancyTree voir `keyPathSeparator` pour récuperer le chemin au lieu de le mettre dans data-content lors de la construction de l'arbre en php ?
