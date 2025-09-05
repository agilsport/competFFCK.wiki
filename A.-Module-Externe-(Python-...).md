## Intégration de modules externes 
Le competFFCK intègre un serveur de Socket qui permet l'échange de données JSON entre des clients (Python, PHP, ...)
* Dans la Gestion Réseau il faut activer le "Socket Serveur Interne" 
* Renseigner le hostname ou l'adresse IP du serveur ainsi que le port de communication

- Téléchargement competFFCK 5.2s : [https://www.agil.fr/autoUpdate/Data/competFFCK_52s.exe](https://www.agil.fr/autoUpdate/Data/competFFCK_52s.exe)

## Exemple Python
- Téléchargement cmd_competFFCK.py: [https://livecompet.ffck.org/download/cmd_competFFCK.py](https://livecompet.ffck.org/download/cmd_competFFCK.py)
- Le programme est volontairement petit (90 lignes) et a pour but de montrer les principes
- En mode commande cmp_competFFCK.py prend 3 arguments : hostname port json_command
- Il permet de se connecter au serveur socket du competFFCK, de lui envoyer un ordre "JSON" et d'afficher le flux JSON de Retour
- Si par exemple le serveur competFFCK est lancé en 192.168.1.10 sur le port 7000 

### Exemple 1
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;clt&gt;'}"
* alors on aura les infos de la table "Clt" ...
* les clés possibles : code_clt, code_liste

### Exemple 2
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;clt_bateau&gt;', 'code_clt': 'DES_NUM', 'code_liste' : 24}"
* alors on aura les informations de la table Clt_Bateau avec classement Descente (DES_NUM) de la 24ième semaine (24) 
* les clés possibles : code_clt, code_liste, code_epreuve, code_bateau

### Exemple 3
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;clt_bateau_performance&gt;', 'code_clt': 'DES_NUM', 'code_liste' : 24, 'code_epreuve':'C1D', 'perf':5 }"
*  alors on aura les informations de la table Clt_Bateau_Performance (DES_NUM) de la 24ième semaine (24) pour les C1D avec leurs 5 meilleures performances
* les clés possibles : code_clt, code_liste, code_epreuve, code_bateau, perf

### Exemple 4
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;competition&gt;', 'code': 3141 }"
*  alors on aura les informations de la compétition 3141 (Table Competition, Competition_Course, Competition_Course_Phase

### Exemple 5
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;resultat&gt;', 'code_competition': 3141, 'code_course' : 1, 'code_phase' : 1, 'code_epreuve' : 'K1HU15'}"
*  alors on aura les resultats (temps, classement , ...) de la compétition 3141 pour la course 1, phase 1 et pour les K1HU15
* les clés possibles : code_competition, code_course, code_phase, code_epreuve, code_bateau, 

### Exemple 6
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;liste_coureur&gt;', 'matric': '514877,514878'}"
*  alors on aura les licenciés FFCK dont les matricules sont 514877 ou 514878

### Exemple 7
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;liste_bateaux&gt;', 'origine' : 'DES', 'code' : 'K1H463013,K1H461151' }"
*  alors on aura les bateaux DES = Descente dont les codes sont K1H463013 ou K1H461151 (ainsi que les équipiers composant le bateaux) 
 
### Exemple 8
* Dans le competFFCK on est en mode Chrono ou Gestion pénalité sur une compétition
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;race_load&gt;' }"
* alors on aura les informations complètes sur la compétition avec toutes ses courses et ses phases

### Exemple 9
* Dans le competFFCK on est en mode Chrono ou Gestion pénalité sur une compétition
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;epreuve_load&gt;' }"
* alors on aura les informations complètes de tous les bateaux avec les temps et les classements de toutes les courses et phases

### Exemple 10
* Dans le competFFCK on est en mode Chrono ou Gestion pénalité sur une compétition
* cmd_competFFCK.py 192.168.1.10 7000 "{'key': '&lt;bib_load&gt;', 'bib':27 }"
* alors on aura les informations complètes du Bateau qui a le dossard 27

## Exemple Client de Notification 
- Téléchargement : [https://livecompet.ffck.org/download/client_notification.py](https://livecompet.ffck.org/download/client_notification.py)
* Ici en python on se connecte en client de Notification sur le competFFCK et on reçoit en temps réel les informations de chrono ...
* Dans le source il faut adapter le host et le port ...
* Exemples de Notification  
* <on_course>  Indique la clock "chrono" du serveur ainsi que les bateaux en courses avec leur temps tournants 
* <passage_insert> Indique les heures de passages au départ, aux inter, à l'arrivée 
* <bib_insert> : Indique le temps d'un dossard à un point de passage ...
* Dans cette version j'ai traité les <on_course> plus en détails, les autres clés sont affichées en json 



