# Mise en œuvre 

En java, la Conception de logiciel cryptographique se déroule sous 3 axes et avec l'aide de providers  

3 Étapes sont remarquables dans chaque axe : Récupération (R), Initialisation (I), Exploitation (E)

### Génération des clés :

Engine : KeyGenerator 

(R) : Kg = KeyGenerator.getInstance (“algo ”)                                              Algo : (AES, DES, 3DES)

(I) :  Kg.init (Key Size)

(E) : Secret key = kg.generate ();

### Chiffrement :

Engine : Cipher

(R) : cipher C = Cipher.getInstance(“algo/modeoperatoir/padding”)	(AES/CBC/PKCS5Padding)

(I) :  C.init(Cipher.ENCRYPT_MODE,key,AlgorithmParameterSpec)

(E) : 	C.update(byte[]);
	C.dofinal(byte[]);

### Déchiffrement :  

Engine :  

(R) : cipher C = Cipher.getInstance(“algo/modeoperatoir/padding”)	(AES/CBC/PKCS5Padding)

(I) :  C.init(Cipher.DECRYPT_MODE,key,AlgorithmParameterSpec)

(E) : 	C.update(byte[]);
	C.dofinal(byte[]);
