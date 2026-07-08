### **Progression normales intérprétation LUA**

Ce qu'on a en magasin actuellement

	lua_State* l = _luaOpenState();
	_luaSetEnvLong(l, "code_competition", codeCompetition);
	_luaSetEnvLong(l, "code_course", codeCourse);
	_luaSetEnvLong(l, "code_phase", codePhase);
	_luaSetEnvString(l, "epreuve", epreuve);
	_luaSetEnvUserDataDriver(l, "db", new sqlDriver(sqlDRIVER_OWNER_NONE, this, this->m_engine));

	_luaSetEnvFunction(l, "GetNbInscrits", &_sqlDatabaseProgressionGetNbInscrits);
	_luaSetEnvFunction(l, "GetNbPartants", &_sqlDatabaseProgressionGetNbPartants);
	_luaSetEnvFunction(l, "GetNbPartis", &_sqlDatabaseProgressionGetNbPartis);

_Exemple de ce qu'on pourrait aussi mettre en place dans le competFFCK si on ne veut que les personnes arrivées_

      _luaSetEnvFunction(l, "GetNbArrivees", &_sqlDatabaseProgressionGetNbPartis);

Exemple ou fait progresser la moitié des partnats en phase Suivante

_(math.floor(GetNbPartants()/2))    = on prend la moitié des "partants" arrondi à l'entier inférieur (matfloor)_

### **Paramétrage des progressions via Interprétation Json**


Progression type Piges SLA (1 groupe en qualification puis on crée 2 groupes A et B pour faire 1 finale Scratch (A) et une finale avec uniquement des U18 (B) => nécessite un travail sur les editions pour bien afficher bien sur

{"cut":8, "filter":"Critere == 'U18'", "cut_filter":5}
= on prend 8 personne sans critères et on prend 5 personne avec critère U18 (avec prise en compte de créations de groupes A et B (dans le dur du programme)

<img width="1646" height="441" alt="image" src="https://github.com/user-attachments/assets/7590a204-f725-4d6e-a87b-7f02771081dd" />

ou

Progression type France descente (avec étranger dans la start list). Ici on utilise le colonne "critere" des inscriptions avec une identification "ETR" pour les étrangers et nn doit faire progresser 2 personnes  sans critère "ETR" les français du chpts de France + 1 personne avec critère "ETR" (étranger)
{"cut":2, "filter":"Critere == 'ETR'", "cut_filter":1, "group_ab":false}   
= on prend 2 personne sans critères et on prend 1 personne avec critère ETR  + on ne tiens pas compte de la construction de groupes A et B

Exemple ci dessous ou on fait progresser 1 personne de Q1 (sans critère) à finale + une personne "ETR" de Q1 a la finale  puis on fait a nouveau progresser  1 personne de Q2 (sans critère) à finale + une personne "ETR" de Q2 a la finale
<img width="1650" height="378" alt="image" src="https://github.com/user-attachments/assets/652d81c6-8ffe-41fc-b5f5-6c56a66869a0" />
