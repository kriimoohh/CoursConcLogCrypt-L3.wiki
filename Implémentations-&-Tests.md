# Implémentations

Nous choisissons pour ce cas de travailler suivant un certains nombre de schéma 

mais d'abord expliquons quels sont les taches de notre logiciel : 

Dans un premier temps il se doit de nous générer la clé avec laquelle on Chiffre 
Puis avec la clé générer et le fichier a chiffrer il s'occupe du processus de chiffrement 
et enfin il se doit de faire le chemin inverse pour nous rendre lisible notre chiffré 

![Capture d’écran](https://user-images.githubusercontent.com/42696620/95935969-f7140400-0dc3-11eb-9f53-f666c0611fa1.png)

D'abord parlons des configs: nous avons utilisé dans ce cas l'algorithme utilisé est le AES avec une taille de clé égale à 128bits 

Ainsi comme définis dans le schéma il faut d'abord procéder à la génération de clé 
### Génération de clé

Pour ce faire on a besoin de connaitre l'algo (AES) la taille de la clé (Key size) et l'emplacement ou enregistrer la clé 

### Chiffrement

Après génération de clé on passe au chiffrement qui lui a besoin de l'algo aussi, de la clé, du fichier a crypter, et de la destination ou mette le crypté 
Ainsi dans les configurations on renseigne aussi l'algo, le mode opératoire et le Padding
Une fois ces éléments rassemblés, la méthode gère le chiffrement avec Cipher et il nous sort un chiffré 

### Déchiffrement

IL a exactement le même procédé que le chiffrement sauf que le Cipher cette fois Déchiffre et sort le fichier en clair