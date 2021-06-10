# Ce que j'ai fait le 10 juin

Malgré l'incorporation de la table column_grouping dans ma base de donnée (qu'on avait réussi à importer depuis un fichier csv avec la commande COPY), le TAP ne fonctionnait pas : le problème est résolu, le nom des colonnes était en majuscule dans le xml ce qui ne collait pas avec la bdd puisqu'ils y étaient en minuscules. En a suivi un problème de droit que j'ai résolu, le TAP fonctionne correctement désormais et on pourra trafiquer le .jar plus tard quand François aura obtenu une réponse.

Pour le code python, il ne se lançait pas car je n'avais pas modifié la variable d'environnement PYTHONPATH. Ce problème est réglé, je vais pouvoir correctement étudier le code.