# Suivi du 8-9 juin

Démonstration du TAP mis en place avec François et implémentation d'un usecase à l'intérieur (pas fini).
Pour implémenter la table, il faut d'abord remplir une base de donnée avec COPY (! il faut enlever les espaces en trop)
Ensuite on édite les fichiers de volt pour donner les bons paramètres.

ERREUR : une colonne n'existerait pas dans la table (elle existe pourtant bien en local) -> je chercherai une solution plus tard

On a fait un visio pour planifier la suite -> je dois regarder et utiliser le code python pour le comprendre.

J'ai lu certaines parties du code (4xmm_detections, mapping_generator, quelques appender, Vodml instance...) mais j'ai du mal à comprendre les liens entre chaque parties et comment elles interagissent entre elles. Il y aussi un problème de module qui ne veut pas s'importer correctement, j'ai essayé de regarder comment fixer le problème mais je n'ai pas trouvé la solution (sachant que je rencontre le même problème sous Windows et Linux).

(LM) Installation des packages (Linux) et execution:
``` shell
cd python
pip3 install -r .requirement.txt
export PYTHONPATH=`pwd`
echo $PYTHONPATH
python3 ./client/demo/4xmm_detections.py
```