Pour une version stable de GRR, veuillez vous reporter au dépôt officiel : [Jérôme Devome](https://github.com/JeromeDevome/GRR/tree/GRR-3.3.1).
Ici, je mets à la disposition de la communauté une version de développement de GRR avec l'ambition de maintenir une version stabilisée et enrichie. Le code peut évoluer régulièrement. La stabilité n'est pas garantie.

Les contributions sont bienvenues, notamment pour internationaliser les pages qui ne le sont pas.

Ci-dessous un aperçu du travail suivi:
1. jusqu'au 08/10/2017:
- correction de bugs
- modification de liens dans la partie CAS-SSO, mais j'ai une erreur non résolue [résolue au 23/10/2017]: Error: Internal script failure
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
3. jusqu'au 23/10/2017:
- reprise de la documentation GRR 1.9.6 et début de mise à jour
- déplacement des bibliothèques phpCAS vers le dossier /include
- reprise des patches utilisés dans GEPI pour utilisation derrière un reverse-proxy  
Ces deux dernières modifications semblent fonctionnelles: merci de tester !
4. jusqu'au 30/10/2017:
- corrections de code diverses
- ajout d'une fonction d'importation d'utilisateurs depuis l'ENT elycée, devrait fonctionner avec un ENT K d'école de Kosmos, merci pour les retours de tests
- affichage de la colonne gauche de l'admin dans la page admin_import_users_csv.php
- poursuite de la mise à jour de la documentation
5. jusqu'au 13/11/2017:
- corrections de code diverses
6. jusqu'au 18/11/2017 : 
- modification de la gestion des jours fériés et vacances scolaires
- corrections de code diverses
7. jusqu'au 24/11/2017:
- correction de code sur la page edit_entry.php
- ajout d'un lien vers la page year.php depuis le numéro de l'année dans les pages month*.php
8. jusqu'au 18/12/2017:
- finalisation du paramétrage de la connexion CAS-SSO en page admin_config_sso.php
- colorisation des jours fériés et de vacances dans la page year.php
- modification de la page admin_room.php pour afficher toutes les ressources d'un site donné
- correction de bugs signalés par scoubinaire sur le forum

À venir:
- ajout d'une fonctionnalité d'échange entre deux réservations
- modification de la page year.php
- allègement de la fonction d'insertion dans les pages admin_import_csv_direct.php, admin_import_udt.php, admin_import_xml_edt.php pour éviter les pbs de timeout