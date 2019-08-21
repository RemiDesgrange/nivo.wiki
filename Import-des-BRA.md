Météofrance donnes accès au bra brut (xml) et compilé (pdf). [Page officielle](https://donneespubliques.meteofrance.fr/?fond=produit&id_produit=265&id_rubrique=50).

L'accès peut également se faire sur le ftp de meteofrance : [ftp.meteo.fr](ftp://ftp.meteo.fr/FDPMSP/Pdf/BRA/)

Pour bâtir le HTML du bra, on utilise une feuille de transformation XSLT (dispo sur le ftp, ou [ici](https://donneespubliques.meteofrance.fr/donnees_libres/Pdf/BRA/bra.xslt)). 

## process utilisé 

Dans le cadre de nivo, le process utilisé pour récupérer un ou des bra a une date précise est le suivant:

* Essai de télécharger un fichier `bra.<date>.json` qui contient, pour chaque massif, la date exact du bra (date + heure). Il peut y avoir plusieurs dates, qui correspondent à chaque publication (mise à jour) du BRA. Chose bizarre/amusante. Le XML contient un champ "AMENDEMENT", qui, même en cas de mise a jour est toujours placé à `false`.
Si le téléchargement du fichier échoue, alors il n'y a pas de BRA pour ce jour là. Il n'existe pas de fichier `lastBra.js` comme pour les données nivose ou synop, si on veut récupérer tout un pan de BRA, il faut dans ce cas passer par le ftp. Ce FTP a de gros soucis, le nombre de connexion est limité a 20 simultané, sa disponibilité est donc... erratique :disappointed:  . 
* Une fois la date récupéré pour les BRA de tout les massifs, on peut télécharger, pour tout les massifs le fichier xml du bra (ou PDF, mais dans notre cas).
* Ensuite on parse le BRA pour récupérer les infos et les structurer dans les tables de la base de données SQL.