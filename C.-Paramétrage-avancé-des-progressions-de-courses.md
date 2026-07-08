**Progression normales intérprétation LUA**

_Ce qu'on a en magasin actuellement_

	lua_State* l = _luaOpenState();
	_luaSetEnvLong(l, "code_competition", codeCompetition);
	_luaSetEnvLong(l, "code_course", codeCourse);
	_luaSetEnvLong(l, "code_phase", codePhase);
	_luaSetEnvString(l, "epreuve", epreuve);
	_luaSetEnvUserDataDriver(l, "db", new sqlDriver(sqlDRIVER_OWNER_NONE, this, this->m_engine));

	_luaSetEnvFunction(l, "GetNbInscrits", &_sqlDatabaseProgressionGetNbInscrits);
	_luaSetEnvFunction(l, "GetNbPartants", &_sqlDatabaseProgressionGetNbPartants);
	_luaSetEnvFunction(l, "GetNbPartis", &_sqlDatabaseProgressionGetNbPartis);
_	_
_Exemple de ce qu'on pourrait aussi mettre en place_	
_luaSetEnvFunction(l, "GetNbArrivees", &_sqlDatabaseProgressionGetNbPartis);


**exemple**

(math.floor(GetNbPartants()/2))    = on prend la moitié arrondi à l'entier inférieur (matfloor)

**Via Json**

{"cut":2, "filter":"Critere == 'ETR'", "cut_filter":1, "group_ab":false}   
= on prend 2 personne sans critères et on prend 1 personne avec critère ETR  + on ne tiens pas compte de la construction de groupes A et B

{"cut":8, "filter":"Critere == 'U18'", "cut_filter":5}
= on prend 8 personne sans critères et on prend 5 personne avec critère U18 (avec prise en compte de créations de groupes A et B (dans le dur du programme)
<img width="1646" height="441" alt="image" src="https://github.com/user-attachments/assets/7590a204-f725-4d6e-a87b-7f02771081dd" />

