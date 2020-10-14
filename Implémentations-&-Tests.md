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

## Test

Dans cet exemple on essai de chiffré un fichier simple créé puis de le déchiffrer 

On a l'interface de base 

![Capture d’écran 1](https://user-images.githubusercontent.com/42696620/95939077-d8653b80-0dca-11eb-8e7f-f0b8ef4d579a.png)


Puis on génère la clé de chiffrement et il nous demande ou enregistrer la clé  

![Capture d’écran 2](https://user-images.githubusercontent.com/42696620/95939084-dac79580-0dca-11eb-9fc3-e15c4286fe94.png)


On remarque qu'il indique ou a été enregistré la clé (karim.you) 

![Capture d’écran 3](https://user-images.githubusercontent.com/42696620/95939094-ddc28600-0dca-11eb-905c-aef0fd2811a2.png)


Ensuite on passe au chiffrement, on renseigne le fichier de la clé puis celui a chiffrer  

![Capture d’écran 4](https://user-images.githubusercontent.com/42696620/95939103-e0bd7680-0dca-11eb-94a7-05059b5304be.png)


dans notre cas on crée le fichier directement (fichier.txt)

![Capture d’écran 5](https://user-images.githubusercontent.com/42696620/95939111-e4e99400-0dca-11eb-8c31-a14e1722a293.png)

un fois ces champs renseigné on lui indique ou enregistrer le chiffré 

![Capture d’écran 6](https://user-images.githubusercontent.com/42696620/95939141-f0d55600-0dca-11eb-9ae4-d8426ce76967.png)


Puis on vérifie le fichier (Encrypted.txt)

![Capture d’écran 7](https://user-images.githubusercontent.com/42696620/95939151-f632a080-0dca-11eb-9afc-03a81fb3685a.png)

Pour le déchiffrement c'est exactement le même procédé on renseigne les fichiers puis la destination

![Capture d’écran 8](https://user-images.githubusercontent.com/42696620/95939158-f92d9100-0dca-11eb-9325-fff6109e9a78.png)

Et on vérifie le résultat 

![Capture d’écran 9](https://user-images.githubusercontent.com/42696620/95939167-fe8adb80-0dca-11eb-835f-2033f3c3543b.png)

