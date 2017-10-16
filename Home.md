En créant cette branche de GRR, et en attendant que Jérôme Devome prenne en compte les modifications apportées, je mets à la disposition de la communauté une version de GRR avec l'ambition de maintenir une version stabilisée et enrichie.

Les contributions sont bienvenues, notamment pour internationaliser les pages qui ne le sont pas.

Ci-dessous un aperçu du travail suivi:
1. jusqu'au 08/10/2017:
- correction de bugs
- modification de liens dans la partie CAS-SSO, mais j'ai une erreur non résolue: Error: Internal script failure
2. jusqu'au 15/10/2017:
- modification de .gitignore : exclusion des fichiers /include/cas.inc.php et /include/config.inc.php 
- mise à jour du fichier des vacances scolaires (source index-education)
- dialogue pour le choix de la zone de vacances scolaires (France)
- ajout d'une table _calendrier_vacances, d'où modification du no de version et passage en RC
- modification de la page admin_calend.php pour en faire une page de choix entre:  
-- l'ancienne page admin_calend.php renommée admin_calend2.php  
-- une page permettant de supprimer toutes les réservations avant une date donnée  
-- une page permettant de supprimer toutes les réservations après une date donnée  
-- une page permettant de réserver en masse à partir d'un fichier csv  
-- une page permettant de réserver en masse à partir d'un fichier csv issu du logiciel UnDeuxTemps  