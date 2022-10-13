# Introduction 

Vous retrouverez dans ce guide tutoriel les informations nécessaires pour **prendre en main l’outil COMPET FFCK**. Le document met en avant **les manipulations générales** (indépendantes de la discipline liée à la compétition), puis met à disposition à la fin de chaque partie **des spécificités liées à chaque discipline.** Nous vous invitons à vous rendre dans ces sous-parties selon la discipline pour laquelle vous administrez la compétition. En fin de document, vous retrouverez **des problèmes concrets rencontrés par les utilisateurs de l’outil sous forme de Foire aux questions (FAQ).** Celle-ci sera alimentée régulièrement selon vos remontées. **Nous sollicitons donc votre participation pour maximiser l’exhaustivité de ce document.** 

# I.	Avant la compétition 

> ## A.	Télécharger le logiciel FFCK Compet sur vos PC de course.

Cliquez sur le lien de téléchargement du logiciel disponible sur le site agil.fr : 
* Version Windows : [https://www.agil.fr/competFFCK ](https://www.agil.fr/competFFCK )  
 
![image](https://user-images.githubusercontent.com/113111026/189613818-2b3fcf7a-cca8-45b8-be81-d8d981879586.png)
 
Remarques : 
-	Sous Windows, la version du système d’exploitation doit être au minimum Windows 7.                       
-	Votre ordinateur doit avoir à minima les caractéristiques suivantes : 4 GO de mémoire vive, 2GO d’espace de stockage disponible. 
 
 
![image](https://user-images.githubusercontent.com/113111026/189614079-ace9f7f8-c4e3-4edb-914c-8f8238ba8b01.png)
![image](https://user-images.githubusercontent.com/113111026/189614104-469423dd-1794-4f7e-81e3-9e0b13a24caa.png)
![image](https://user-images.githubusercontent.com/113111026/189614126-7b77f514-78af-4dd2-856a-585a99881ce8.png)
![image](https://user-images.githubusercontent.com/113111026/189614144-6a7cc96d-ffde-49af-9b3e-1bb5c923a240.png)
![image](https://user-images.githubusercontent.com/113111026/189614166-bb7f158c-524d-4b30-b13a-9d33bf179769.png)
![image](https://user-images.githubusercontent.com/113111026/189614176-51b1e3ba-7765-4a06-b580-fb98fbf91552.png)

 
 
 
 
1.	**Double-cliquez sur [Install_competFFCK_64bits_32K]**
2.	Sous Windows, une fenêtre avec le message « Windows a protégé votre ordinateur » peut s’ouvrir. Dans ce cas,** cliquez sur [Informations complémentaires]**
3.	**Cliquez sur [Exécuter quand même]**
4.	Le message « Voulez-vous autoriser cette application provenant d'un éditeur inconnu à apporter des modifications à votre ordinateur ? ». Dans ce cas, **cliquez sur [OUI]**
5.	Choisissez le dossier de destination
6.	**Cliquez sur [Suivant]**
7.	Sélectionnez l’option [CompetFFCK + Environnement (MySql – APACHE – PHP : lagaron) ]
8.	**Cliquez sur [Suivant]**
9.	Sélectionnez le dossier du menu Démarrer
10.	**Cliquez sur [Suivant]**
11.	**Cliquez sur [Installer]**

Remarque : 
_Il est préférable de ne pas installer le logiciel dans le chemin d’accès suivant [C :  Programmes ou Programmes Files]. En effet, si vous avez préparé votre compétition sur un ordinateur et que vous souhaitez qu’un autre ordinateur soit serveur, vous ne pourrez pas le transporter le logiciel et les données de votre compétition sur une clé avec un simple copier/coller._
_En cas de transport du logiciel avec un copier/coller, vous devrez tout de même paramétrer le réseau du PC (Voir partie sur le paramétrage du réseau [ICI](https://github.com/agilsport/competFFCK/wiki/Tutoriels#bparam%C3%A9trage-des-adresses-ip-des-ordinateurs-de-course))_

![image](https://user-images.githubusercontent.com/113111026/193069309-c68423ce-2a5f-436f-afec-38858df3f58d.png)
**CompetFFCK est installé sur votre PC.**

## B.	Préparer sa compétition
### 1.	Mettre à jour COMPET FFCK 
Avant chaque compétition, veillez à ce que votre version du logiciel soit la plus récente. En effet, une version obsolète pourrait générer des difficultés dans le paramétrage de votre compétition. 
  

 
![image](https://user-images.githubusercontent.com/113111026/193067926-cac6b3ec-62fb-4fb1-82ca-cdb5b9af98e4.png)
1.	Allez dans la rubrique [Téléchargement]
2.	Cliquez sur [Logiciel]
3.	Si vous n’avez pas la dernière version du logiciel, vous pourrez la télécharger. Sinon, un message indiquant que vous disposez de la version la plus récente apparait. 

![image](https://user-images.githubusercontent.com/113111026/193069287-1d3d9053-61d8-436a-8e1b-1a032ece9910.png)
**Vous disposez de la version la plus récente de COMPET FFCK.**

### 2.	Synchroniser le serveur FFCK 
Afin de disposer des dernières informations mises à jour du serveur FFCK (rafraichir les compétitions), il est nécessaire de synchroniser le cloud FFCK. 
 
![image](https://user-images.githubusercontent.com/113111026/193068076-a8210a69-feac-4aae-9dff-aa4ea466da80.png)
1.	Allez dans la rubrique [Synchronisation Cloud]
2.	Cliquez sur [Total]. 

_Remarque : _
_Nous recommandons une synchronisation totale avant chaque compétition afin que les paramètres de course soient à jour. Cette opération peut prendre un certain temps. _


![image](https://user-images.githubusercontent.com/113111026/193069271-df7f8358-2ea2-4240-824d-264fba32c2cc.png)
**Vous disposez des dernières données issues du serveur FFCK.**

### 3. Importer une course inscrite au calendrier national

_Remarques : _
_-	Vous devez disposer d’une connexion internet pour réaliser cette opération. _
_-	La base de données locale s’affiche en bleu, la base de données du serveur FFCK (ou « Cloud) s’affiche en orange. _

Pour paramétrer une compétition dans COMPET FFCK, vous devrez soit créer totalement la course sur votre base locale, soit récupérer les informations de votre compétition  (liste des inscrits, club organisateur, type de compétition, etc.) qui ont été renseignées sur l’extranet  pour les importer en local, sur votre ordinateur de course. 

![image](https://user-images.githubusercontent.com/113111026/193068986-c908da3f-f196-4de0-a947-0cff1c38d1b6.png)
1.	Sélectionnez la discipline, puis affichez les compétitions prêtes à être importées en cliquant sur [Cloturée]. 
2.	Dans le cloud FFCK, cliquez sur la compétition qui vous concerne. 
3.	Cliquez sur l’icône [Copie] pour copier la compétition sur votre base de données locale. 

![image](https://user-images.githubusercontent.com/113111026/193069071-8660d2fa-2240-4863-88db-a21b54db941a.png)

4.	Dans la base locale, cliquez sur la discipline qui vous concerne
5.	Votre compétition doit apparaitre

_Remarque :_
_La compétition est désormais sur votre base locale, ce qui signifie que vous pouvez effectuer plusieurs modifications, faire des tests, sans risque de modifier le fichier d’origine de la compétition, toujours disponible dans la base FFCK._
 
![image](https://user-images.githubusercontent.com/113111026/193069151-458d0237-1dcd-4964-aa49-29a208c1e120.png)
** Votre compétition est désormais prête à être configurée.** 

### 4.	Configuration de la compétition 

A cette étape de la préparation de votre compétition, vous devez vérifier et configurer ses informations générales. 

![image](https://user-images.githubusercontent.com/113111026/193069515-f1cfdf0a-a8a8-4d9b-a65b-4fd2632e3502.png)
1.	Sélectionnez votre compétition, puis cliquez sur [paramètres]

![image](https://user-images.githubusercontent.com/113111026/193069560-016c7374-ddb6-452b-aedf-08a6300c723f.png)
2.	Vérifiez les informations relatives à la compétition. Par défaut, les paramètres sont renseignés par les gestionnaires des commissions nationales. Si une information est erronée ou manquante, contactez la commission nationale pour que la modification soit effectuée . 
3.	Indiquez la/les dates de l’évènement.
4.	Réitérez l’opération pour la course 2. 
5.	Cliquez sur [Enregistrer].

_Remarque : _
_Dans cette partie, des spécificités existent selon la discipline de la compétition. Pour en savoir plus, rendez-vous dans les tutoriels dédiés ([SLALOM](https://github.com/agilsport/competFFCK/wiki/Tutoriels/_edit#_Configuration_de_la), DESCENTE, DRAGON BOAT, MARATHON, OCEAN RACING)_
_De manière générale, pensez à enregistrer vos modifications avant de fermer une page._

![image](https://user-images.githubusercontent.com/113111026/193069871-7d1ed3af-df85-4d4d-a02c-c472537eb5fd.png)
Votre compétition est configurée . 

### 5. Gérer les inscriptions des participants

Dans un premier temps, il convient de mettre à jour les licenciés et les bases de données selon la discipline. 

![image](https://user-images.githubusercontent.com/113111026/193073044-1806c309-0a39-4e2b-bf3f-b58b7646430a.png)
1.	Dans [Téléchargement]
-	Pour les compétitions de SLALOM et DESCENTE : Chargez les licenciés et la base correspondant à la discipline de votre compétition.
-	Pour les autres compétitions : Chargez simplement [Licence]


![image](https://user-images.githubusercontent.com/113111026/193073172-c8ef214e-2935-4d44-a12c-2122f8760f6c.png)
2.	Sélectionnez votre compétition, puis cliquez sur [inscription]

Les inscriptions étant clôturées, il y a normalement tous les inscrits renseignés dans cette interface. Vous pouvez consulter toutes les informations relatives aux participants (ex. vérifier qu’il y a un certificat médical valide, un niveau de pagaie couleur suffisant, etc.). 

#### a)	Mettre à jour la base de données inscriptions

Dans un premier temps, vérifiez que tous les prérequis pour participer à la compétition soient renseignés. Procédez à une mise à jour des informations pour visualiser les dernières données à jour. 
Afin d’avoir les dernières informations sur licenciés (pagaie couleur, certificat médical, points), mettez à jour la base de données inscriptions :

![image](https://user-images.githubusercontent.com/113111026/193073421-3d164304-573b-4c06-bc80-9e1c5ccb09cd.png)
1.	Cliquez sur le menu déroulant [Outil]

![image](https://user-images.githubusercontent.com/113111026/193073480-ec4630e2-aa5e-447f-a3dc-91e7958ebedf.png)
2.	Cliquez sur [Mise à jour Totale]

_Remarque : _
_Faites cette mise à jour le plus tard possible (2 jours avant la compétition) afin d’avoir des dernières informations en vigueur le jour de la compétition (notamment les points).  _

![image](https://user-images.githubusercontent.com/113111026/193073562-ab26943f-4d4d-4944-b762-bea6d2f23ed0.png)
Les informations concernant les inscrits à la compétition sont à jour.  

#### b)	Informations erronées/manquantes/niveau insuffisant d’un participant

S’il manque des prérequis à un participant, sa ligne se surligne en rouge. Dans l’exemple ci-dessous, il manque au licencié un certificat médical valide.

![image](https://user-images.githubusercontent.com/113111026/193073761-72868a16-a4fc-4796-a211-1cbb5e8640ac.png)
Dans cette situation, rendez-vous dans l’extranet de la FFCK pour modifier les champs bloquants. 

#### c)	Inscrire un licencié dans COMPET FFCK

Dans le cas où vous souhaiteriez inscrire un participant après la clôture des inscriptions : voici la démarche à suivre : 

![image](https://user-images.githubusercontent.com/113111026/193073940-ac5d7461-1621-4bd8-81df-8e7f74dc5d9e.png)
1.	Cliquez sur [Inscription]

![image](https://user-images.githubusercontent.com/113111026/193074003-eb1f84b3-fd8a-4c2f-84e7-f7b807beadfd.png)
Deux possibilités : 
2.	a. Le licencié a déjà participé à une compétition fédérale dans la discipline de la compétition. Cliquez sur [+ Bateau]
2.	b. Le licencié n’a jamais participé à une compétition fédérale dans la discipline de la compétition.
Cliquez sur [+ Licencié]

![image](https://user-images.githubusercontent.com/113111026/193074146-87008c00-44a6-4e31-91d1-e35392761183.png)
3.	a. Recherchez le bateau existant et le club. 
4.	a. Cliquez sur [Ajouter]

![image](https://user-images.githubusercontent.com/113111026/193074188-6c06d1d0-0d92-442d-b746-f679a546223c.png)
3.	b. Recherchez le licencié et associez-le à une épreuve
4.	b. Cliquez sur [Ajouter]

![image](https://user-images.githubusercontent.com/113111026/193074230-d36ccc12-18fc-4238-b1b8-53eec1b7da40.png)
5.	Le licencié est inscrit à la compétition. Ses informations apparaissent tout en bas de la liste.

![image](https://user-images.githubusercontent.com/113111026/193074304-3251f2bd-a37c-44bf-98a0-94a672e21d37.png)
Le licencié est inscrit à la compétition. 

### 6.	Gérer les inscriptions des officiels
Au minimum, veuillez renseigner les Juges Arbitres et le gestionnaire de courses qui apparaitront sur les feuilles de résultats.
 
![image](https://user-images.githubusercontent.com/113111026/193074407-62721f91-a4a3-41fd-97d2-4afa3771552a.png)
1.	Cliquez sur [Juges et Officiels]

![image](https://user-images.githubusercontent.com/113111026/193074460-540038d0-0822-4d61-9574-9bbfd22e920c.png)
2.	Cliquez sur [+Ajouter] 
3.	Renseignez les informations demandées (nom, prénom, club, fonction lors de la compétition)
4.	Cliquez sur [Ajouter]

![image](https://user-images.githubusercontent.com/113111026/193074537-2b7ac1e8-0d3e-4e37-8889-7a2671ce277e.png)
Les officiels de la compétition sont inscrits et apparaitront automatiquement sur les résultats.

_Remarque : _
_Nous recommandons fortement d’établir une liste exhaustive des officiels afin de pouvoir les tenir au courant des évolutions et des formations sur COMPET FFCK. _

### 7.	Gérer les dossards
#### a)	Vérifier l’ordre des épreuves

Par défaut, le logiciel fait apparaitre les épreuves dans l’ordre défini dans le règlement. Vous pouvez cependant le modifier manuellement dans le logiciel. Définir l’ordre des épreuves est important car il défini l’ordre d’attribution des dossards.  

![image](https://user-images.githubusercontent.com/113111026/193074785-03812af4-5416-4392-a76d-c09c81773d63.png)
1.	Cliquez sur [Dossard]

![image](https://user-images.githubusercontent.com/113111026/193074833-7bdfe634-22a9-42d2-a0f5-e944c7cd89a2.png)
2.	Cliquez sur [Ordre des Epreuves]
3.	Sélectionnez l’épreuve que vous souhaitez décaler
4.	Cliquez sur [Monter] ou [Descendre] pour faire reculer ou avancer l’épreuve.
5.	Cliquez sur [Valider]

![image](https://user-images.githubusercontent.com/113111026/193076173-f9134285-096d-4fdd-81f1-b354f01d2e2f.png)
L’ordre des épreuves est établi pour l'attribution des dossards. 

#### b)	Attribuer les numéros de dossards 

![image](https://user-images.githubusercontent.com/113111026/193076319-b889326a-5e1b-433a-96d6-7b6f59799557.png)
1.	Dans la ligne d’épreuve, choisissez le numéro du premier dossard de l’épreuve. (Ex. 1, 10, 100, …). Automatiquement, les dossards sont attribués dans l’ordre croissant. Vous pouvez également modifier à quel numéro de dossard commence chaque épreuve. (exemple : faire commencer à chaque fois sur une dizaine.)
2.	Enregistrez les modifications.  

![image](https://user-images.githubusercontent.com/113111026/193076403-0024cbd1-a720-481a-9d18-add22fe85766.png)
Les numéros de dossard ont été attribués.

#### c)	Anticiper l’attribution de dossards à de nouveaux participants pas encore inscrits.

Afin de prévoir d’éventuelles inscriptions de dernière minute, vous pouvez décider de créer un décalage dans l’attribution des dossards entre chaque épreuve pour pouvoir les attribuer le jour-j à vos participants. 

![image](https://user-images.githubusercontent.com/113111026/193076597-685984f8-d0dd-4ada-a15b-b4fe28962af2.png)
1.	Dans la ligne d’épreuve, dans la colonne [Décalage], choisissez le nombre de décalage que vous souhaitez créer. Automatiquement, le même décalage sera effectué pour les épreuves ultérieures. Dans notre exemple, un écart de 2 dossards a été configuré pour chaque épreuve. Ce qui signifie, que 2 concurrents imprévues peuvent rejoindre chaque épreuve. (ex. En C1H, nous pourrons attribuer les dossards 21 et 22.)
2.	Enregistrez les modifications.

#### d)	Supprimer un dossard 

Il arrive que des dossards soient manquants lors de compétitions. Dans ce cas, le logiciel permet de les supprimer pour qu’ils ne soient pas attribués.

![image](https://user-images.githubusercontent.com/113111026/193076725-0a2d88ed-66d8-420d-8b49-71123121bb28.png)
Dans cet exemple, le dossard numéro 12 a été perdu :
1.	Cliquez sur le [+] dans la ligne correspondante au numéro 12. 
2.	Cliquez sur [Enregistrer]

![image](https://user-images.githubusercontent.com/113111026/193076774-4ae7e5ce-f4c1-47a1-94b6-f1ff2ef0a77c.png)
La ligne [Dossard vide] signifie que le dossard a été supprimé. Il est donc ignoré et ne sera pas attribué. 
![image](https://user-images.githubusercontent.com/113111026/193076862-4b7f84cf-fa7b-4271-ba1a-4b2355a51826.png)
Le dossard sélectionné ne sera pas attribué.

#### e)	Vérifier les participants inscrits sur plusieurs épreuves

Vous pouvez obtenir la liste des participants qui « doublent » ou « triplent », c’est-à-dire la liste des participants inscrits sur plusieurs épreuves dans une même compétition. Vous pouvez ainsi les identifier, afin par exemple d’adapter le programme de la compétition pour que ce soit réalisable ou de statuer sur une impossibilité à doubler ou tripler.

![image](https://user-images.githubusercontent.com/113111026/193077858-ba9ce2c0-8450-4dde-9965-4b4713e801c2.png)
1.	Cliquez sur le [Equipiers Multiples] 
2.	La liste des participants qui « doublent » ou « triplent » apparait. 

![image](https://user-images.githubusercontent.com/113111026/193077942-f39d440c-7315-4304-98d1-a635d265bd42.png)
Vous pouvez adapter votre programme pour que les participants puissent doubler ou tripler ou statuer sur la suppression d’inscriptions. 

### 8.	Editer le programme de la compétition

Vérifiez tout d’abord que l’ordre des épreuves est correct (Voir : [Vérifier l’ordre des épreuves](https://github.com/agilsport/competFFCK/wiki/Tutoriels/_edit#_V%C3%A9rifier_l%E2%80%99ordre_des)). 

#### a)	Programmer les horaires de départs.

![image](https://user-images.githubusercontent.com/113111026/193078049-7cf644e5-65c6-45f0-832c-691d6de64c98.png)
1.	Cliquez sur [Programme]

![image](https://user-images.githubusercontent.com/113111026/193078081-bb7ea45f-152b-4813-a530-7b20833c53f5.png)
2.	Renseignez l’écart (en secondes) que vous souhaitez entre chaque départ. Vous pouvez faire le choix d’étendre cette valeur à toutes épreuves en dessous.  
3.	Renseignez l’écart (en secondes) que vous souhaitez entre chaque épreuve.
4.	Renseignez l’heure de début de l’épreuve au format 00h00:00 (Ex. Pour commencer à 9h00, écrivez « 090000 ».
5.	Calcul automatique de l’heure de fin de chaque épreuve
6.      Il s’agit de l’état de l’épreuve. Le passage d’un état à un autre se fait de manière automatique, sauf pour le passage d’Officieux à Officiel  : 
(1)	En attente  L’épreuve doit être programmée
(2)	Programmée  L’épreuve est programmée
(3)	En cours  L’épreuve est en train de se dérouler 
(4)	Officieux  L’épreuve est terminée mais les résultats officiels ne sont pas encore sortis
(5)	Officiel -> Les résultats officiels sont disponibles. 
7.	Visualiser les participants de l’épreuve et leur horaire de départ.

![image](https://user-images.githubusercontent.com/113111026/193078177-ea47a310-2e12-4233-9600-068124048a6b.png)
Les horaires de départs sont définis. 

#### b)	Imprimer les listes de départs 

![image](https://user-images.githubusercontent.com/113111026/193078213-f52178fb-ad17-4978-82bb-032091ffed58.png)
1.	Sélectionnez la ou les listes de départs que vous souhaitez imprimer 
2.	Cliquez sur [Impression]
3.	Cliquez sur [Liste de Départ]

![image](https://user-images.githubusercontent.com/113111026/193078273-7a7c2267-5408-4111-9333-67b5ad5e6393.png)
4.	Cliquez sur l’icône [Imprimante]
5.	Sélectionnez votre imprimante
6.	Cliquez sur [Imprimer]

![image](https://user-images.githubusercontent.com/113111026/193078370-4013ae6a-c747-4aaa-93b9-f39ec1a99099.png)
Vos listes de départs sont imprimées.  

### 9.	Installer des périphériques
#### a)	Installer un chronomètre 

[BIENTOT DISPONIBLE]

### 10.	Définir les progressions

Dans le paramétrage des compétitions dans CompetFFCK, vous devez configurer les progressions. Cette configuration se traduit par une définition de la structuration des manches de votre compétition. Pour définir les progressions, voici comment procéder :

#### a)	Choisir le bon type de compétition 

![image](https://user-images.githubusercontent.com/113111026/194853608-d14eb4c7-fe41-47cf-bc35-44b98582493d.png)
1.	Sélectionnez votre compétition
2.	Cliquez sur [Paramètre]
C’est ici que vous allez définir les progressions. 

![image](https://user-images.githubusercontent.com/113111026/194853733-1202dbe4-1a3e-4513-8e48-dce953d9a95b.png)
3.	Des types de compétitions sont pré-paramétrés selon la discipline de votre compétition. Ce choix va impacter toute la structure de votre compétition par la suite. Choisissez le modèle qui convient le mieux.

#### b)	Paramétrage des progressions

![image](https://user-images.githubusercontent.com/113111026/194853896-3cf0796e-fc6a-4248-bb3a-9036cea52ce5.png)

![image](https://user-images.githubusercontent.com/113111026/194854194-2648098a-cf2a-426b-a004-22b09dc9abb0.png)

**Exemple 1.**

J’organise une compétition de slalom et souhaite l’organisation suivante pour les K1H Séniors. Ils sont 20 au départ. 
Je souhaite deux manches et faire le classement en fonction du meilleur chrono des deux phases. Je choisis le TYPE B (1 ou 2 manches de qualification, la meilleure des 2).

![image](https://user-images.githubusercontent.com/113111026/194854284-5d6eadb4-3d38-40da-99f8-0efd199ae4c6.png)

1.	Sur les 20 au départ, tous (*) participent à la deuxième manche (Q2)
2.	L’ordre des départs de la Q2 sera établi dans l’ordre croissant (asc) des dossards (dos)

**Exemple 2.** 

Je souhaite une manche de qualification, puis une finale. Je choisis le TYPE A [1 manche de qualification et 1 manche finale]

![image](https://user-images.githubusercontent.com/113111026/194854361-0a92d24f-b87d-4ca7-90f7-011a2c3fc7a2.png)
1.	Sur les 20 au départ en manche de qualification (Q), 10 se qualifient en finale (F). Les autres sont éliminés.
2.	L’ordre des départs de la finale (F) sera établi dans l’ordre décroissant (desc) du classement (clt) de la manche de qualification (le dernier qualifié passe en premier).

**Exemple 3.** 

Je souhaite une manche de qualification, puis une finale. Je choisis le TYPE A [1 manche de qualification et 1 manche finale]
![image](https://user-images.githubusercontent.com/113111026/194854541-1062255c-330e-436a-a22c-65647518b745.png)
1.	Sur les 20 au départ en manche de qualification (Q), 8 se qualifient en finale A, le reste (12) en finale B. 
2.	L’ordre des départs de la finale (F) sera établi dans l’ordre décroissant (desc) du classement (clt) de la manche de qualification (le dernier qualifié passe en premier).

**Exemple 4.**

Je souhaite une manche de qualification 1, une manche de qualification 2, une demi-finale et une finale. Je choisis donc le TYPE C [2 manches de qualification, 1 manche de 1/2 finale et 1 manche de finale] :
![image](https://user-images.githubusercontent.com/113111026/194854639-4698e085-12ac-47fa-a5a0-6da0d03b5d67.png)
1.	Sur les 20 au départ en phase de qualification (Q1), Il y en a 5 qui se qualifient directement pour la demi-finale (DF).
2.	Le reste (15), passent par la une seconde phase de qualification (Q2) 
3.	Sur les 15 de la Q2, 5 se qualifient en demi-finale (DF), les autres sont éliminés
4.	Sur les 10 participants à la DF (5+5), 6 se qualifient pour la finale (F), les autres sont éliminés
5.	L’ordre de départ des DF est le suivant : ceux qui sont passés par la phase Q2 passeront avant ceux qui se sont qualifiés directement en DF dès la Q1. 
6.	Les ordres de départs de la DF et la F seront par établis à partir du classement inversé (le dernier passe en premier) des Q1, Q2 et DF. L’ordre de départ de la Q2 sera établi dans l’ordre des dossards (exemple. Dossard 2, puis 4, puis 5, 8, 9,12,…). 


## C.	Spécificités de préparation de la compétition selon les disciplines 
### 1.	SLALOM 
#### a.	Configuration de la compétition

Pour les compétitions de slalom des informations spécifiques sont à vérifier et à renseigner : 

![image](https://user-images.githubusercontent.com/113111026/193221965-f0ec5583-9cc0-4916-b2c0-2206598b6033.png)
1.	Cliquez sur [Paramètre] 

![image](https://user-images.githubusercontent.com/113111026/193222051-c5e2f139-7231-470e-9beb-5db959e2bd05.png)
2.	Par défaut, il y a 18 portes de paramétrées. Vous pouvez modifier cette valeur. 

![image](https://user-images.githubusercontent.com/113111026/193222593-383b7130-bf8f-4b08-8181-d9d9d60b26e0.png)
3.	Cliquez sur la liste déroulante [Type de course], puis sélectionnez celui qui correspond à votre schéma de compétition. Ce choix va impacter la suite du paramétrage. 

![image](https://user-images.githubusercontent.com/113111026/193222103-76b74e3f-f488-4c05-8c5f-c518caef39cf.png)

Paramétrez la progression, c’est-à-dire les règles qui définissent le nombre de participants passant de la phase source à la phase cible. Pour en savoir plus, rendez-vous dans la partie [Définir les progressions](https://github.com/agilsport/competFFCK/wiki/Tutoriels/_edit#_D%C3%A9finir_les_progressions)

3.	Définissez la phase source.
4.	Définissez la phase cible
5.	Définissez la progression
6.	Définissez l’ordre
7.	Définissez la clé
8.	Définissez le sens 

#### b)	Installation de TRAPS MANAGER (outil de gestion des pénalités) sur le PC de courses

TRAPS est l’outil indispensable à télécharger pour gérer les pénalités pendant vos compétitions de slalom. Connecté à COMPET FFCK, celui-ci facilitera la gestion de course. 
Pour télécharger cet outil, rendez-vous sur http://www.traps-ck.com/doku.php?id=applications  

![image](https://user-images.githubusercontent.com/113111026/193223389-282e9fca-7a00-42ca-b1b0-ab7dfaf18fa6.png)
Installez la version qui correspond à votre système d’exploitation. 

_Remarque : _
_Nous recommandons d’installer TRAPS MANAGER sur le PC_Pénalités. Le chronométrage quant à lui doit être effectué sur un autre PC (le PC_Chrono, qui est serveur). En effet, en cas de coupure de la liaison entre les PC, il sera plus compliqué de récupérer les impulsions du chrono que celles de TRAPS MANAGER. _

![image](https://user-images.githubusercontent.com/113111026/193223778-f8a4f28a-b79e-4a70-91a5-1442deffad55.png)
TRAPS MANAGER est installé sur le pc de course  

#### c)	Installation de l’application TRAPS sur mobile
Les téléphones mobiles avec l’application TRAPS, permettront aux juges de portes présents sur le bassin de notifier les pénalités. Les informations remontent ensuite dans le PC_Pénalités.
Installez l’application en cliquant sur le lien de téléchargement suivant : http://www.traps-ck.com/traps-nolock.apk ou rendez-vous sur http://www.traps-ck.com/doku.php?id=applications et cliquez sur le lien : 

![image](https://user-images.githubusercontent.com/113111026/193224531-8a1df467-513c-45a2-9249-37b6c09b5e4a.png)

![image](https://user-images.githubusercontent.com/113111026/193224730-85685c2c-d043-45bb-9962-7a1a4bd53373.png)
L’application TRAPS est installée sur le/les téléphones des juges de portes. 

#### d)	Importer la liste des compétiteurs dans TRAPS MANAGER

![image](https://user-images.githubusercontent.com/113111026/193224820-27e1a842-0cd5-4681-808c-795fe7f6771b.png)

1.	Effectuez un clic droit sur votre compétition
2.	Cliquez sur [Export PCE Course 1 phase 1]
3.	Enregistrez le fichier PCE dans un dossier dans lequel vous pourrez facilement le retrouver

![image](https://user-images.githubusercontent.com/113111026/193224888-8e462fb3-7633-42de-adf5-397decb5d244.png)

4.	Cliquez sur la barre de tâches

![image](https://user-images.githubusercontent.com/113111026/193224934-3e302dcd-9969-40ff-aa05-08e3e58412b5.png)
5.	Cliquez sur [Charger liste de dossards avec fichier PCE]

![image](https://user-images.githubusercontent.com/113111026/193224989-e45a1ca3-ac7f-4e1c-9e1b-aa0c791aa9ac.png)

6.	Cliquez sur [remplacer]

![image](https://user-images.githubusercontent.com/113111026/193225030-667ff1b6-8d82-4c2d-991f-002b522ca53d.png)

7.	Sélectionnez votre fichier PCE
8.	Cliquez sur [Ouvrir]

![image](https://user-images.githubusercontent.com/113111026/193225070-25206b22-67b8-4776-b4b6-01f8e8a064af.png)

9.	Votre liste des départs apparait dans l’ordre défini dans COMPET FFCK

![image](https://user-images.githubusercontent.com/113111026/193225107-355bf447-14c5-44b9-a790-ef8897d44ec1.png)

10.	Par défaut, les compétiteurs sont triés par ordre croissant de dossards. Attention à bien mettre dans l’ordre de passage défini dans COMPET FFCK. (Ex. Si l’ordre de passage est l’ordre inversé du classement issu de la manche de qualification, vous devrez le définir ici.) Pour cela, cliquez sur la liste déroulante [Ordonnés selon :]

![image](https://user-images.githubusercontent.com/113111026/193225165-74bfdd20-4f3a-4c18-87b4-5806ad75fd2c.png)

11.	Choisissez l’ordre [heure de départ]

![image](https://user-images.githubusercontent.com/113111026/193225238-249ddd4b-f10c-4348-b5bd-2d5dd0ed8616.png)
La liste des participants est importée dans TRAPS MANAGER  

#### e)	Importer les dossards dans l’application mobile TRAPS
Ouvrez l’application sur votre téléphone mobile. Celui-ci doit être connecté au même réseau que l’ordinateur de courses dans lequel est ouvert TRAPS MANAGER.

![image](https://user-images.githubusercontent.com/113111026/193225371-d5e24742-45bd-480b-9aaa-eb575ca3af7b.png)

1.	Cliquez sur le menu déroulant
2.	Cliquez sur [Charger liste dossards]

![image](https://user-images.githubusercontent.com/113111026/193225437-69347c35-17cf-42f6-a122-2f9f7f51c851.png)
Les dossards sont importés dans l’application TRAPS

#### f)	Définir les portes dans TRAPS  
Vous allez devoir paramétrer le nombre de portes que vous avez disposées. Rendez-vous dans l’application TRAPS

![image](https://user-images.githubusercontent.com/113111026/193225521-5f89fb1c-6caa-4e4c-b8a8-4f9a1b0f74b0.png)

1.	Cliquez sur le menu déroulant
2.	Cliquez sur [Pénalités]
3.	Cochez [Envoyer les pénalités]
4.	Cochez [Par wifi à TrapsManager] et [Détection automatique sur le réseau Traps Manager]
5.	Cliquez sur [OK]
6.	Cliquez sur le menu déroulant

![image](https://user-images.githubusercontent.com/113111026/193225591-8a8d7fc3-cef9-43f2-a734-0364091f081a.png)

7.	Cliquez sur [Définir portes]
8.	Cochez les portes que vous souhaitez voir apparaitre, puis appuyez sur [ok] (Ex. les 5 premières portes)
9.	Les portes correspondantes s’affichent sur votre écran

_Remarque : _
_S’il y a plusieurs juges de portes, chaque juge doit paramétrer les portes dont il a la responsabilité sur son mobile. Ainsi, un juge peut par exemple devoir paramétrer les portes 1 à 5, puis un au 6 à 10, et un autre 11 à 12. _ 

![image](https://user-images.githubusercontent.com/113111026/193225822-62c66b5b-06fe-4fbb-bcac-cc87143e9d4d.png)
Les portes sont paramétrées dans TRAPS. 

#### g)	Lier COMPET FFCK à TRAPS MANAGER

Dans un premier temps, si ce n’est pas déjà fait, vous devez configurer le périphérique Traps dans COMPET FFCK. Pour ça, commencez par télécharger le fichier suivant : 
http://www.traps-ck.com/CompetFFCK/traps.lua et déposez le dans C:\competFFCK\device (répertoire par défaut de CompetFFCK)
Lancez ensuite CompetFFCK.

![image](https://user-images.githubusercontent.com/113111026/193226042-e9999ef0-3ea4-4276-91a5-dc787509d367.png)

1.	Cliquez sur l’icône orange [Gestion des périphériques]

![image](https://user-images.githubusercontent.com/113111026/193226097-dfc58c37-9961-4c24-b798-18aadc9fce21.png)

2.	Cliquez sur [+ Ajouter]

![image](https://user-images.githubusercontent.com/113111026/193226161-41267a76-09c6-42d8-bdaf-61c6230b1c5b.png)

3.	Cliquez sur [Tous les Périphériques], puis [OK]

![image](https://user-images.githubusercontent.com/113111026/193226214-841f18f5-489c-4313-8e10-e419a48371f2.png)

4.	Cliquez sur [Serveur TRAPS (traps.lua)], puis [OK]

![image](https://user-images.githubusercontent.com/113111026/193226256-7ba4a901-5bc9-4cbf-81fb-5c19ba7a583d.png)

5.	Le serveur TRAPS est activé. 

![image](https://user-images.githubusercontent.com/113111026/193226357-44ac596c-9c81-4be9-a622-e9c0743bf4d2.png)

6.	Allez dans l’administration de votre compétition, puis [Programme], puis dans la page [Gestion des pénalités. Copiez l’adresse serveur TRAPS qui s’affiche en bas de votre écran.

![image](https://user-images.githubusercontent.com/113111026/193226414-13b7c168-05e5-4721-b1d4-9daea567b320.png)

7.	Cliquez sur [CompetFFCK]
8.	Collez/Recopiez l’adresse serveur récupérée dans CompetFFCK
9.	Activez la connexion à CompetFFCK.

![image](https://user-images.githubusercontent.com/113111026/193226456-f094930c-c5b6-49c8-bece-0b63b105f7b0.png)

10.	CompetFFCK est lié à TRAPS Manager lorsque ce message apparait en haut à droite de votre interface TRAPS Manager.

![image](https://user-images.githubusercontent.com/113111026/193226585-63136d49-ed7d-46f7-baf1-1390ea424579.png)
TRAPS Manager est lié à Compet FFCK. Le logiciel est prêt à transmettre les pénalités à CompetFFCK. 

# II.	Pendant la compétition
## A.	Gestion des horaires

[BIENTOT DISPONIBLE]

## B.	Gestion du chronométrage

[BIENTOT DISPONIBLE]

## C.	 Diffuser en live avec l’outil LiveResult
### 1.	Diffuser en live en réseau local

L’outil LiveResult permet de diffuser les résultats de votre compétition en direct sur une page web dédiée. L’intérêt de diffuser le LiveResult en (réseau) local est de permettre un affichage sur un grand écran ou pour que le speaker (pas forcément situé au même endroit que la gestion de course) puisse accéder aux résultats en direct. 

_Remarque : _
_Il est recommandé d’utiliser un ordinateur spécifiquement pour cet usage. Celui-ci doit être client de notifications du PC_Chrono (serveur). Nous l’appellerons « PC_Live »_

#### a)	Télécharger WS_Canoe
Avec le PC_Live : 
1.	Allez sur le lien suivant :  https://github.com/agilsport/competFFCK/wiki/Web-Sockets-competFFCK

![image](https://user-images.githubusercontent.com/113111026/193228747-aa35decc-858c-4c6d-a8b5-5603f0c86f80.png)

2.	Cliquez sur le lien de téléchargement

![image](https://user-images.githubusercontent.com/113111026/193228795-72a5ebfd-bfcd-4ef6-b536-cb03b42b3918.png)

3.	Choisissez le chemin suivant : [competFFCK]  [laragon]  [www] 
4.	Décompressez le fichier ici

![image](https://user-images.githubusercontent.com/113111026/193228887-2c14cda8-075b-4d53-bb91-dd6022c29b50.png)
Votre CompetFFCK est prêt à diffuser en live ses résultats. Il ne reste plus qu’à le configurer dans CompetFFCK. 

#### b)	Se connecter au réseau de course
Pour que le PC_Live puisse diffuser les résultats de la course, vous devrez au préalable le connecter au réseau de course. Pour voir comment faire, rendez vous dans la rubrique [Paramétrage des adresses IP des ordinateurs de course.](https://github.com/agilsport/competFFCK/wiki/Tutoriels/_edit#_Param%C3%A9trage_des_adresses)

_Remarque : _
_Pour connecter le PC_Live au réseau de course, privilégiez une connexion filaire (câble éthernet) au réseau wifi pour plus de stabilité_. 

#### c)	Configurer LiveResult dans CompetFFCK

Vous devez pour cela récupérer votre adresse IP (celle du réseau de course), pour la renseigner dans CompetFFCK. Plusieurs méthodes existent pour la récupérer. En voici une:

![image](https://user-images.githubusercontent.com/113111026/193229382-6f1eab51-beec-4795-a604-ec6a3b754d5c.png)

1.	Ouvrez votre panneau de commandes pour récupérer votre adresse IP.

![image](https://user-images.githubusercontent.com/113111026/193229448-bcd6f2bd-7e6e-406a-b050-d3a8a0a64c3b.png)

2.	Tapez la commande `ipconfig`
3.	Un certain nombre d’informations apparaissent. Copiez l’IPv4 (ici : 192.168.163.27)

![image](https://user-images.githubusercontent.com/113111026/193229671-c712f0ca-17a3-4c75-aa34-56e75d0bdb0e.png)

4.	Dans CompetFFCK, ouvrez le [panneau de configuration]

![image](https://user-images.githubusercontent.com/113111026/193230284-3280a30c-22ee-44a7-9068-12ba822ad75a.png)

5.	Configurez le Serveur WebSocket (pour diffuser le live)
-	Cochez la case [Activation]
-	Collez votre adresse IP 
-	Sélectionnez le port [9000]
6.	Configurez le Client de Notification (Pour récupérer les données produites par le PC_Chrono) (Serveur)
-	Cochez la case [Activation]
-	Tapez l’adresse IP du PC_Chrono (serveur)
-	Sélectionnez le port [9000]
-	Sélectionnez le filtre [Uniquement les notifications de temps et de pénalités]
Fermez la fenêtre de configuration. 

![image](https://user-images.githubusercontent.com/113111026/193230336-5434f36b-6b31-4e13-874b-502c1f38249e.png)

7.	Vérifiez que votre adresse IP soit bien prise en compte
8.	Sélectionner votre compétition
9.	Cliquez sur [Programme]

![image](https://user-images.githubusercontent.com/113111026/193230376-cc8ba221-a4c8-44c7-b941-28f4f5b82491.png)

10.	Sélectionnez la phase que vous souhaitez diffuser (ici : la phase de qualification 1)

![image](https://user-images.githubusercontent.com/113111026/193230425-e1c3a744-8fae-4440-9e18-c8b34ba04cf3.png)

11.	Choisissez le mode de diffusion
a)	Cliquez sur [Chrono] pour diffuser une compétition ne nécessitant pas la gestion de pénalités
b)	Cliquez sur [Gestion] pour diffuser une compétition nécessitant la gestion de pénalités (Slalom)

![image](https://user-images.githubusercontent.com/113111026/193230479-575cfa73-71ff-450a-903a-ab5cb8b7dedc.png)

12.	Ouvre une page web, puis renseignez l’url suivant : [VotreIP/ws_canoe/live.html]. 
13.	L’icône [Live] apparait lorsque la diffusion fonctionne 
14.	Cliquez sur le lien pour vous rendre dans le live

![image](https://user-images.githubusercontent.com/113111026/193230536-0f8e7b4d-579d-4478-bbd9-299ef6058fa6.png)

15.	Cliquez sur le live [En cours]

![image](https://user-images.githubusercontent.com/113111026/193230580-72a3d654-7a66-4213-ac03-993aacd506c9.png)

![image](https://user-images.githubusercontent.com/113111026/193230665-47b3c1c6-e416-4bf0-8161-dfb56a2d8a3f.png)
Le live est diffusé en local. (Toute personne connectée sur le réseau de compétition peut désormais accéder aux résultats en direct). 

#### c)	Diffuser une nouvelle phase 

Entre chaque phase de votre compétition, vous devez arrêter la diffusion du live pour la réactiver pour la phase suivante (ex. Phase de qualification, puis finale). 
Pour se faire, vous devez quitter la fenêtre [Gestion] (si compétition de slalom) ou [Chrono] (si autre discipline). Sélectionnez ensuite la nouvelle phase à diffuser, puis réouvrez la fenêtre [Gestion] ou [Chrono] comme expliqué dans la partie ci-dessus.

![image](https://user-images.githubusercontent.com/113111026/193230814-ee8a26a7-1939-4163-ac7f-b5852d1b92c5.png)
Vous diffusez désormais la nouvelle phase de la compétition.

#### d)	Stopper la diffusion du live

A la fin de la compétition, lorsque tous les résultats ont été publiés officiellement, stoppez la diffusion du live et effacez du LiveResult les résultats de votre compétition. Pour cela, vous devez vider le cache du LiveResult (la sauvegarde des données).

![image](https://user-images.githubusercontent.com/113111026/193230917-7ff4d5c1-0240-4509-8d17-f8271f7e3006.png)

1.	Dans vos documents, allez dans le dossier [Cache] de CompetFFCK
2.	Sélectionnez le fichier cache et supprimez-le. 

![image](https://user-images.githubusercontent.com/113111026/193230977-18f552ac-8aa2-4279-9721-66138452c7b1.png)

![image](https://user-images.githubusercontent.com/113111026/193231021-83ab8617-9ebd-4219-a4ac-d929f5f3ed31.png)
Les résultats de votre compétition sont dépubliés.

#### e)	Pour aller plus loin :  Créer un affichage dynamique sur grand écran

Pour un affichage sur un écran géant, il peut être intéressant d’afficher de manière dynamique les résultats. 
En effet, dans l’état, la fenêtre ne va indiquer que les premiers concurrents et vous devrez « scroller » manuellement pour afficher les derniers résultats, ce qui peut être très chronophage. Il existe une solution simple pour que les résultats défilent automatiquement.

_Remarque : _
_Cette commande semble fonctionner uniquement sur le navigateur web Chrome_

![image](https://user-images.githubusercontent.com/113111026/193231168-2c34ff45-d78d-4173-9b63-29cfaab841b6.png)

1.	Dans votre page web, dans l’url de la page de résultats rajoutez l’extension suivante : [scrolling=10&delay=5#]
L’extension [scrolling=10&delay=5#] signifie :
-	Scrolling=10 : Les participants s’affichent 10 par 10 à l’écran
-	Delay=5 : La durée d’affichage est de 5 secondes. 
Vous devrez adapter ces valeurs en fonction de la taille de votre écran, du type de compétition et du nombre de participants. 
Pour optimiser l’affichage, nous vous recommandons également de paramétrer un affichage plein écran pour que la barre de tâche n’apparaisse pas à l’écran :

![image](https://user-images.githubusercontent.com/113111026/193231217-b6378999-be46-4cdd-ba17-6be084934a1b.png)

2.	Cliquez sur les 3 petits points en haut à droite de votre navigateur 
3.	Cliquez sur l’icône [Plein écran]

![image](https://user-images.githubusercontent.com/113111026/193231283-b3bd26b8-31b5-4597-a246-f50bf4cb2ff9.png)
Les résultats apparaissent de manière dynamique  

#### f)	Pour aller plus loin : Personnaliser l’affichage du LiveResult

[BIENTOT DISPONIBLE]

### 2.	Diffuser en live sur internet 
Vous pourrez diffuser rendre accessible le lien pour que les spectateurs puissent suivre les courses. L’outil est lié à Compet FFCK. Les données affichées proviennent des outils chronomètres et de Traps Manager

_Remarque : _
_Il est recommandé d’utiliser un ordinateur spécifiquement pour cet usage. Par ailleurs, le PC devra être connecté en simultané sur 2 réseaux : Le réseau de course (pour récupérer les données) et un réseau internet (pour diffuser en ligne). Par conséquent, vous devrez vous munir soit :_
_-	D’un PC disposant d’un port Ethernet _
_ou_
_-	D’un PC et d’une clé wifi. (non recommandé, plus instable)_

1.	Raccordez votre PC Live Result au réseau de course (soit en filaire, soit en wifi). Pour voir comment faire, rendez-vous dans la rubrique [Paramétrer les adresses IP des ordinateurs de course](https://github.com/agilsport/competFFCK/wiki/Tutoriels/_edit#_Param%C3%A9trage_des_adresses)
2.	Connectez votre PC à un réseau internet. 
3.	Ouvrez CompetFFCK en mode client.

![image](https://user-images.githubusercontent.com/113111026/193231653-358459af-fce4-4963-a250-8239d2e76850.png)

4.	Cliquez sur l’icône [Gestion de réseaux] 
5.	Paramétrez le Client Websocket
a)	Activez le Client Websocket
b)	Renseignez l’adresse IP 51.83.71.198
c)	Renseignez le port 20001

![image](https://user-images.githubusercontent.com/113111026/193231772-27eb4394-8d99-473f-99ea-97035ca8864d.png)

6.	Paramétrez le Client notification
a)	Activez le Client de notification
b)	Renseigner l’adresse IP du PC serveur de la gestion de course

![image](https://user-images.githubusercontent.com/113111026/193231806-8f2e6894-3a49-4802-baeb-0641323d8c2e.png)

7.	La notification suivante apparait pour indiquer que le réseau est activé. 

![image](https://user-images.githubusercontent.com/113111026/193231846-ca598f1e-ff72-4b93-a691-9627590ebc91.png)

8.	Sélectionnez votre compétition
9.	Cliquez sur [Programme]

![image](https://user-images.githubusercontent.com/113111026/193231887-aaf97e77-a92b-4951-bc9b-04c6ca9807af.png)

10.	Sélectionnez la manche que vous souhaitez diffuser. Vous ne pouvez sélectionner qu’une manche à la fois. Entre 2 manches, reprenez donc à cette étape pour diffuser la suivante. 
11.	a) Pour les compétitions n’impliquant pas de gestion des pénalités, cliquez sur [Chrono]
b)	Pour les compétitons impliquant la gestion de pénalités (slalom), cliquez sur [Gestion]. 

![image](https://user-images.githubusercontent.com/113111026/193231971-acb80334-dec7-427c-af5c-194ac17c3156.png)

12.	Ouvrez votre navigateur internet. Renseignez l’url suivante : http://compet.ffck.org/live/live.html  ou http://compet.ffck.org/live_sla/live.html (SLALOM)
13.	Vérifiez l’état. Ici, l’icône indique que le live est actif
14.	Cliquez sur le lien

![image](https://user-images.githubusercontent.com/113111026/193232084-18a8de0a-3338-4a14-8831-562ea2d58abc.png)

15.	Sélectionnez l’épreuve en cours

![image](https://user-images.githubusercontent.com/113111026/193232113-49d4eecb-98ea-43da-951e-1115db745094.png)

![image](https://user-images.githubusercontent.com/113111026/193232172-3f844354-9e3d-4940-9b3b-3e8714ea3091.png)
Les résultats de votre compétition sont diffusés en live sur internet. Vous pouvez diffuser le lien.  

## D.	Imprimer les résultats et les listes de départs des phases suivantes 

[BIENTOT DISPONIBLE]

## E.	Spécificités pendant la compétition selon les disciplines  

[BIENTOT DISPONIBLE]

# III.	Préparer son matériel
## A.	Fonctionnement d’un réseau 
### 1.	Qu’est-ce qu’un réseau ? 

Pour communiquer entre eux, les ordinateurs ont une adresse réseau appelée « Adresse IP » (exemple : 192.168.0.20) et un nom. Des ordinateurs reliés ensembles forment un réseau local qui doivent posséder une même plage d’adresse pour pouvoir communiquer. 
	Exemple de plages d’adresses couramment utilisées :
-	192.168.0.1 à 192.168.0.254 
-	192.168.1.1 à 192.168.1.254
-	10.0.0.1 à 10.0.0.254

Schéma simplifié d’un réseau : 
 
![image](https://user-images.githubusercontent.com/113111026/195086230-9cf272cb-d414-4b28-87a0-1b79b2759df9.png)

Le Switch ou hub : Ils servent comme point de connexion commun pour les périphériques d'un réseau.

### 2.	Les adresses IP 
Généralement, c’est le routeur le maître des adresses, on parle de DHCP. Il donnera une adresse unique à chaque ordinateur ou périphérique mais cela ne nous arrange pas car nous souhaitons connaître à l’avance l’adresse des ordinateurs. 
Pour cela, nous serons obligés de faire l’attribution manuellement sur chaque ordinateur connecté (en filaire ou wifi). On parle d’IP fixe. 

### 3.	Clients et serveur

L'architecture client/serveur désigne un mode de communication entre plusieurs ordinateurs d'un réseau qui distingue un ou plusieurs postes clients du serveur : chaque logiciel client peut envoyer des requêtes à un serveur. Un serveur peut être spécialisé en serveur d'applications, de fichiers, de terminaux, ou encore de messagerie électronique.
En savoir plus sur l’architecture Serveur-Clients : 
http://www.ordinateur.cc/r%C3%A9seaux/R%C3%A9seaux-locaux/74239.html

Dans le cadre d’une compétition administrée avec le logiciel CompetFFCK, l’architecture Serveur-Clients est à privilégier. Voici nos recommandations : 
L’ordinateur le plus puissant sera paramétré comme serveur, tous les autres seront clients de celui-ci. 
**Serveur** : **le PC_Chrono** car c’est lui qui enregistre les données brutes (temps) indispensables au calcul des résultats. 
**Clients** : 
-	**PC_Pénalités** : Recevra les impulsions des Traps dans Traps manager et enverra au serveur les temps compensés. 
-	**PC_Impression** : Servira à imprimer les listes de départs et les résultats. 
-	**PC_Live** : Servira à afficher les résultats en live en local (par exemple sur un écran géant) et/ou sur internet. 
Voici un schéma simplifié d’un réseau de course :
 
![image](https://user-images.githubusercontent.com/113111026/195086453-5960099b-3f2b-4956-8882-81b70b1e9715.png)

Photographie d'une installation de course:
![image](https://user-images.githubusercontent.com/113111026/195086572-c59fe59c-7a8c-4b4f-a595-cae3c53f016e.png)

 
Zoom sur le radiocoms : 
 
![image](https://user-images.githubusercontent.com/113111026/195086600-57326195-ef06-4450-bc69-eb1ea6195266.png)

Zoom sur le switch hub :
 
![image](https://user-images.githubusercontent.com/113111026/195086629-f8550ea4-1dd4-48c3-a8d9-41188c23fb51.png)

Raccordez tous les PC au Switch hub pour les paramétrer sur le même réseau.


## B.	Paramétrage des adresses IP des ordinateurs de course

Comme évoqué ci-dessus, vos ordinateurs doivent être connectés sur une adresse IP commune pour communiquer. Voici comment changer manuellement les adresses IP de vos PC de compétition. 
Sous Windows 10 : 
 
![image](https://user-images.githubusercontent.com/113111026/195086865-3aa1398a-f447-4f4b-a0c4-53fd0ee8d080.png)

1.	Ouvrez le panneau de configuration et cliquez sur [Réseaux et internet]

![image](https://user-images.githubusercontent.com/113111026/195086927-3e06a556-7563-4499-98e0-c9d0b62f2111.png)

2.	Ouvrez le [Centre des réseaux et Partages] 

![image](https://user-images.githubusercontent.com/113111026/195086956-73434a1f-6dbb-4959-ae0b-5b6e96ec8e82.png)

3.	Cliquez sur le lien Connexions

![image](https://user-images.githubusercontent.com/113111026/195086974-18acbae0-809f-46c2-965c-9c3c6bcc3341.png)

4.	Cliquez sur l'onglet des [propriétés] de la fenêtre qui s'ouvre
5.	Cliquez sur [Protocole Internet version 4 (TCP/IP v4)]

![image](https://user-images.githubusercontent.com/113111026/195087019-88f2bc9f-6031-4b76-8a79-2a7086b8d811.png)

6.	Cochez [Utiliser l’adresse IP suivante]
7.	Saisissez l'adresse IP. Ici, 192.168.0.20

Laisser Passerelle et DNS vides : 
Paramétrage sans accès Internet. Renseigner la passerelle (adresse de votre routeur par ex.) vous permettra de plus facilement gérer vos pare feux et votre réseau sur PC (privé / public etc…)

8.	Saisissez la passerelle par défaut (Information disponible sur la boxe internet)
9.	Sélectionnez Utiliser le serveur DNS suivant et saisissez l'adresse appropriée (Information disponible sur la boxe internet)
10.	Cochez [Valider les paramètres en quittant]
11.	cliquez sur [OK]

Votre PC exploite automatiquement des diagnostics de réseau et vérifie votre connexion.

![image](https://user-images.githubusercontent.com/113111026/195087085-e83bfc23-2299-48ea-b478-afd2d9a05aca.png)
Votre réseau est configuré  

## C.	Paramétrage des Serveur et Clients dans COMPET FFCK

Sur chaque ordinateur, vous devrez ouvrir le logiciel CompetFFCK, puis aller configurer le logiciel selon si votre PC est serveur ou clients. 
 
![image](https://user-images.githubusercontent.com/113111026/195087165-8e71885b-3292-4a26-bc5a-d1d34dcc740a.png)

La configuration de nous préconisons : 

 
![image](https://user-images.githubusercontent.com/113111026/195087238-b00791c9-7937-47ff-9002-1ad10c6b5553.png)


 
![image](https://user-images.githubusercontent.com/113111026/195087271-ec05a689-9a09-45d4-9262-ccf938a02e8e.png)

  
![image](https://user-images.githubusercontent.com/113111026/195087287-6d02195b-d19f-4c93-926d-b09946e5ff20.png)
Votre réseau est fonctionnel.  

## D.	Synchronisation des chronomètres

[BIENTOT DISPONIBLE]

# IV.	Problèmes concrets (FAQ)

### Mon licencié n'est pas encore inscrit. Comment faire pour l'importer dans mon fichier compétition ?
Vous pouvez ajouter, même après la clôture des inscriptions, des participants dans la liste des inscrits sur FFCKCompet en suivant la manipulation suivante ([Inscrire un licencié dans COMPET FFCK](https://github.com/agilsport/competFFCK/wiki/Tutoriels/_edit#_Inscrire_un_licenci%C3%A9)).

### Je souhaite ajouter un participant qui n’est pas dans la base de données fédérale (exemple : étrangers invités sur la compétition), comment faire ?
Si le participant que vous souhaitez inscrire n’est pas dans la base de données fédérale, vous devez l’inscrire manuellement depuis l’extranet, puis l’ajouter dans la liste des inscrits sur FFCKCompet en suivant la manipulation suivante ([Inscrire un licencié dans COMPET FFCK](https://github.com/agilsport/competFFCK/wiki/Tutoriels/_edit#_Inscrire_un_licenci%C3%A9))

_Remarque : _
_Attention à ne pas mettre à jour la liste des inscrits après avoir ajouté ce participant, auquel cas il sera supprimé. Privilégiez donc cette manipulation à la fin de la gestion des inscriptions. _

### Un participant est en retard mais je souhaite quand même le faire participer. Comment le replanifier ? 

![image](https://user-images.githubusercontent.com/113111026/193232941-3e9fc856-6637-4c82-aa69-be29c0a1bdf2.png)

1.	Cliquez sur l’icône œil pour visualiser le détail des ordres de passages

![image](https://user-images.githubusercontent.com/113111026/193233026-e051d341-fc4c-4a12-b053-874757ad045f.png)

2.	Modifier l’horaire de départ du participant (ex. le replacer en dernier de l’épreuve à 11h34.) Tapez « 113400 ». 

![image](https://user-images.githubusercontent.com/113111026/193233066-32816c88-4fe9-4c79-b84c-071040e7d103.png)

3.	Cliquez sur [Non]
4.	Cliquez sur [Enregistrer]

![image](https://user-images.githubusercontent.com/113111026/193233141-34c5d3e3-11a5-4a86-801a-cbd578c33acf.png)
Le passage du participant est replanifié.  

### Je souhaite changer le nombre de sélectionnés pour ma phase cible (ex. finale A) après que la phase source (phase de qualification) se soit déroulée. Comment faire ? 

Vous pouvez modifier le paramétrage des progressions, même après que vos phases de qualifications se soient déroulées. 
Dans mon exemple, 20 participants ont pris le départ en phase de qualification,  puis 5 se sont qualifiés pour la finale.

![image](https://user-images.githubusercontent.com/113111026/194850909-e1bbd829-e997-44f8-aac0-efa48d6092ad.png)

Je souhaite finalement en sélectionner 8 pour la finale : 
Pour cela, rendez-vous dans le paramétrage de votre compétition : 
![image](https://user-images.githubusercontent.com/113111026/194850940-e1964730-5d1c-40be-af5b-f7959b471b73.png)
1.	Cliquez sur [Paramètre]
![image](https://user-images.githubusercontent.com/113111026/194850962-c8e09563-7487-4dc8-ab4c-3c57180728e4.png)
2.	Remplacez la valeur 5 par 8 (8 compétiteurs sélectionnés en finale) 
3.	Cliquez sur [Enregistrer]
![image](https://user-images.githubusercontent.com/113111026/194850988-96da1856-763a-4074-a66d-28d26114539b.png)
4.	Cliquez droit sur la phase source de votre épreuve dont vous souhaitez modifier le nombre de sélectionnés. 
5.	Cliquez sur [Re-passage en Officiel des Epreuves Sélectionnées]
6.	Rafraichissez et enregistrer les modifications. 
![image](https://user-images.githubusercontent.com/113111026/194851028-367728ed-b317-4fcd-8409-ec12c5acc52e.png)
![image](https://user-images.githubusercontent.com/113111026/194851070-32f7f5b2-8dc9-4998-8f9e-24edbeb1fc5d.png)
Vous avez désormais 8 compétiteurs sélectionnés en finale. 

### Comment modifier la composition d'une équipe ou d'un équipage ?

Rendez-vous dans la liste des inscrits à la compétition : 
 
![image](https://user-images.githubusercontent.com/113111026/195295016-bc1666a0-a75c-43f5-b23b-57fe9fd14120.png)
1.	Cliquez sur [Inscriptions]

 
![image](https://user-images.githubusercontent.com/113111026/195295069-feeb2718-0893-4efe-a3da-3bc13c6439f3.png)
Dans cet exemple, nous souhaitons modifier la composition d’un C2H.
2.	Remplacez le numéro de licence du licencié que vous souhaitez remplacer par celui du nouvel équipier. 
Si vous connaissez le numéro de licence du nouvel équipier, passez directement à l’étape 8. 
Si vous ne connaissez pas son numéro de licence, vous pouvez le rechercher facilement avec la manipulation suivante :  

![image](https://user-images.githubusercontent.com/113111026/195295139-0ce10b2f-d410-4219-9cdd-42ed0bcf5dc1.png)

 
3.	Cliquez sur [+ Licencié]

![image](https://user-images.githubusercontent.com/113111026/195295155-9459328f-668e-4f7d-82ac-e464f6a66784.png)

 
4.	Tapez le nom du nouveau participant
5.	Sélectionnez-le dans la liste qui s’affiche
 
![image](https://user-images.githubusercontent.com/113111026/195295179-a75c28e1-e1fc-459a-a34f-baddebb5ce1c.png)

6.	Copiez le numéro de licence
7.	Fermez la fenêtre.
 
![image](https://user-images.githubusercontent.com/113111026/195295208-3bead134-6223-4494-a901-33c28aa5bc09.png)

8.	Collez le numéro de licence du nouvel équipier
9.	Cliquez sur [Oui]

![image](https://user-images.githubusercontent.com/113111026/195295247-8b8bc7c4-98e5-44b6-9864-2364f95598bf.png)
La composition de l’équipage a été modifié 

