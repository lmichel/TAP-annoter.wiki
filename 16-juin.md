# Suivi du 16 juin

Maintenant que tout fonctionne correctement au niveau d'Eclipse et de Tomcat, je me penche sur le code à réaliser. Dans le code python on a les références à raw_data qui sont disponibles. Il faut donc que je récupère le résultat de la requête envoyée pour l'annoter. De plus, le python utilise aussi les fichiers json. Dans un premier temps il semble raisonnable de garder ce format, il faut donc que je garde le json quelque part et que je m'intéresse au traitement de json dans Java (ainsi que xml).

J'ai trouvé une librairie qui me semble appropriée pour le JSON : https://github.com/stleary/JSON-java

La doc est disponible ici : https://stleary.github.io/JSON-java/index.html

Pour le traitement du XML je pense que Grégory a déjà une lib ou du moins une manière de le traiter, je vais relire la réponse au mail et si elle n'est pas complète je lui demanderais.

   ** Réponse FB. **
 En regardant le code de Gregory que je viens de poster sur ce repository dans "Code" je pense qu'il suffirait d'avoir des méthodes qui écrivent chaque élément avce  des lignes comme çà et des appels récursifs
      out.write("<INSTANCE dmrole=\""+var_role+"\" dmtype=\""+var_type+"\"  >");

je suis pas sur qu'on ait besoin de réutiliser du parsing d'xml ????

  ** Réponse à la réponse**

Pour l'instant non étant donné qu'on ne va pas faire ça à la volée mais pour plus tard une fois qu'on aura fini le modèle "à la main" on devrait en avoir besoin non ? (pour écrire le json j'entends)


        
