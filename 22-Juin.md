J'ai enfin réussi à débugger ProductMapper grâce à l'aide de François. Le problème était que je fais .next() dans tout les if, et que du coup on avançais dans l'itérateur à chaque test de condition. Pour palier à cela, j'ai créé un objet qui correspond au .next() au début du while et j'utilise cet objet pour mes conditions. J'ai aussi fait passer le buffer en paramètre de la méthode et non plus en attribut de la classe. J'arrive à écrire dans le fichier, donc passer le out en paramètre fonctionne.

J'ai réorganisé le git sur les conseils de Laurent.

J'ai aussi copié tout les fichiers de blocs mango du répertoire du code python à mon répertoire de travail java.