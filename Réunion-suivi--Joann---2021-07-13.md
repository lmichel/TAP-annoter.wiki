
Présents: Laurent , François, Joann, Mireille

test positif du prog de Joann pour intégrer la nouvelle table Vizier Chandra csc2
- insertion dans la base
- load from file  a partir d ‘un tsv
- lancement de l annoter via vollt
- sortie de la votable annotée

Quelques bugs/ choix de classe à corriger :
- globals : plusieurs ACISBroad insérés / pb des valeurs présentes ds les mapping_componnents de ACIS

- erreurs sur lon/lat : choisir l ‘autre appender avec les ellipses:
référencer une classe d ‘erreur, selon ce qu on rencontre   pour plus tard ds les perspectives

- lon/lat pos existe avec error elliptique  —> adapter le Json
pos.eq —> adapter le json
a completer sur le git lmichel/tap_annoter —> Mireille

* Prochaines étapes 
1. adapter le nom de la table avec le nom de mango.config.json
chercher le fichier <$tablename>.mango.config.json  qd on interroge select * from <$tablename>
si il existe : charger le fichier config json correspondant et invoquer les appenders
2. insérer la documenttaion dans les programme et les readme pour guider un nouvel utilisateur
  action Joann
3. visio vendredi Matin entre tous
notre retour sur la phase de documentation des programmes et Readme associés
4. voir ensemble les éléments utiles pour le rapport
   * plan : a faire en draft par Joann et partager rapidement pour feedback
   * perspectives:  de développements futurs sur ce même thème après le stage

* Discussion
   Propositions de blocs pour le rapport de stage :
   * expliquer ce qu on a demandé
   * le principe du mapping
   * le principe de TAP
   * le modèle MANGO

  * montrer l’objectif principal :
    annoter une sortie VOTABLE de requête TAP avec un modèle IVOA

   * comment on a dé-scoper pour un seul cas bien précis
     * MANGO data model, collections de données specifiques :
     * colonnes groupéees ds Vizier catalog archiove
     * Chandra via  Vizier

   * fil rouge pour le debut:
   la notion de modèle de données  votable est un modèle en soi : description des colonnes.

   si on veut manipuler des concepts objects ‘Metier’ longlatposition, photometry etc , on a besoin de reunir les colonnes dans des     structures d objets .
   les modèles Metier des données astronomiques sont définis dans l’Observatoire Virtuel et standardisés .

   il s’agit donc d’habiller(décorer)  les VOtables avec des métadonnées décrivant
   - une reference d’un modèle existant , ici MANGO ( lien)  et
   - les classes de ce modèle effectivement utilisées/utilisables  pour interpréter le contenu des colonnes .

 * Perspectives après la fin du stage :
   1. épurer les instances dont les attributs sont vides
    modif de l'appender : mettre une instance vide pour une erreur si ses attributs sont notset (vides)

   ex:
     if  all attribute notset  alors , écrire une instance vide .
     a définir: a quel étape faut il effectuer ce nettoyage?
     cf le moment ou on agit sur les valeurs vides et on les met en  « notset »

   2. naviguer dans XML
     xquery : permet de naviguer dans des documents XML
     permettrait de verifier que les documents de Frame existent bien
     et que les dmref= vont déboucher sur un vrai document.

   3. rajouter un logger
     mode debug qui les active ou non le tracé des sorties et erreurs.

   4. quelles données  pour ajuster le json config au vol /
     c’est à dire faire un peu d ‘inférence, à partir des UCD, Units, et structure pour construire un fichier mytable.mango.config.json
     capable de suggérer les classes Mango a utiliser

     exemple:  
      - s’il y a une ucd =pos.eq —> chercher les motifs de ra, dec ou lon, lat et les erreurs
      - s’il y a  une ucd=phot —> chercher les colonnes qui peuvent remplir une magnitude, etc .

     cela ferait appel a du raisonnement connaissant le modèle Mango.

Rapport de stage :
Action Joann : envoyer le plan vers le 22 aout 