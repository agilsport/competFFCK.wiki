### 3.1h : 2021/12/02
- Téléchargement competFFCK : [http://www.agil.fr/autoUpdate/Data/competFFCK_31h.exe](http://www.agil.fr/autoUpdate/Data/competFFCK_31h.exe) 
- Chronométrage : Import d'un Point Passage d'une compétition dans une autre
- Chronométrage : Re-Run Dossard

### 3.1f : 2021/11/19
- Téléchargement competFFCK : [http://www.agil.fr/autoUpdate/Data/competFFCK_31f.exe](http://www.agil.fr/autoUpdate/Data/competFFCK_31f.exe) 
- Correction navigation suivant - précédent dans le Jugement Slalom WebSocket
- Amélioration Génération théorique des départs (plus besoin d'une sequence chrono)
- Amélioration Annulation Départ et Arrivée pour la présentation du dossard

### 3.1e : 2021/11/14
- Téléchargement competFFCK : [http://www.agil.fr/autoUpdate/Data/competFFCK_31e.exe](http://www.agil.fr/autoUpdate/Data/competFFCK_31e.exe) 
- Amélioration Collage Spécial
- Lien sur page GitGub et page téléchargement Agil
- Livraison Jugement et live en WebSocket
* Activation du Jugement Slalom 
1. Dans competFFCK activer dans Réseau le "Serveur Web Socket" en indiquant l'IP et le port
2. Dans le fichier \laragon\www\ws_canoe\js\jugement.js mettre la bonne IP à la ligne 221
3. Rentrer dans la fenêtre de gestion des Pénalités
4. Dans tout navigateur qui a accès au réseau l'url http://ip/ws_canoe permet de faire le jugement

* Activation du Live (Descente) 
1. Dans competFFCK activer dans Réseau le "Serveur Web Socket" en indiquant l'IP et le port
2. Dans le fichier \laragon\www\ws_canoe\js\live.js mettre la bonne IP à la ligne 649
3. Rentrer dans la fenêtre de Chronométrage
4. Dans tout navigateur qui a accès au réseau l'url http://ip/ws_canoe/live.html permet d'avoir le live results Local




