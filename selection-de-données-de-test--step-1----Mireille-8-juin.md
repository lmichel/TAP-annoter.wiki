Mireille Mardi 8 juin 2021

# Jeu de données test: selection initiale
## Liste des tables interessantes a charger dans la base test Postgres 

Remplissage base de données tests 
tables  à insérer dans la basede données tests 
  un exemple de dm-uses case = 1 fichier xml avec des Fields et des daonnées 
—-> creer une table dans la base 


question Mir: 
a quel moment je pourrais utiliser le TAP schema de la base d’origine ? 
Vizier , xcatdb , etc …
car les données des colonnes sont décrites a cet endroit 


VOtables intéressantes pour test d'annotation 

en repartant des situations fléchées de [https://github.com/ivoa/dm-usecases](https://github.com/ivoa/dm-usecases) 

1. vizier ( catalog ) /column grouping 

https://github.com/ivoa/dm-usecases/blob/main/usecases/column_grouping/mango_proposal/vizier_grouped_col_withref.annot.xml
conseil : ignorer la partie mapping 

ce fichier est + récent que la votable stockée en /raw : je préfère repartir de là 

2. precise_astromeytry https://github.com/ivoa/dm-usecases/blob/main/usecases/precise_astrometry/mango_based_proposal/proto_covariance.mangoinstance.xml
3. timeseries https://github.com/ivoa/dm-usecases/blob/main/usecases/time-series/fb%2Bml-proposal/TimeSeriesMangoZTF.annot.xml

## Outils de base pour manipuler en Python des ressources en astro : 
_astropy_  est une library python pour explorer les données en astro . 
elle contient tout un ensemble de fonctions de conversions , transformation de format , etc .

https://docs.astropy.org/en/stable/io/votable/index.html

une autre library: _PyVO _
http://docs.g-vo.org/pyvo/html/index.html

 
