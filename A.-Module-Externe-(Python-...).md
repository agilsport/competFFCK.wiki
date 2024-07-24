## Intégration de modules externes 
Le competFFCK intègre un serveur de Socket qui permet l'échange de données JSON entre des clients (Python, PHP, ...)
* Dans la Gestion Réseau il faut activer le "Socket Serveur Interne" 
* Renseigner le hostname ou l'adresse IP du serveur ainsi que le port de communication

## Exemple Python
- Téléchargement cmd_competFFCK.py: [https://livecompet.ffck.org/download/cmd_competFFCK.py](https://livecompet.ffck.org/download/cmd_competFFCK.py)
- Le programme est volontairement petit (90 lignes) et a pour but de montrer les principes
- en mode commande cmp_competFFCK.py prend 3 arguments : hostname port json_command
