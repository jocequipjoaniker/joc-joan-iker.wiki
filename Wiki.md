# Introducció
Aquest codi és per a un joc Tower Defense. El joc consisteix en col·locar torretes en un mapa per defensar-se dels enemics que segueixen un camí predefinit. El jugador ha de gestionar les seves vides i l'or per comprar noves torretes i millorar les existents. A mesura que el jugador avança en el joc, la dificultat augmenta i els enemics es tornen més forts.

El codi està escrit en JavaScript i utilitza el motor de jocs Phaser per crear el joc. El codi està organitzat en cinc classes principals: _GameScene_, _Enemy_, _Turret_, _Bullet_ i _PauseMenu_. Cada classe representa un element diferent del joc i gestiona la seva lògica.

# Disseny
El joc Tower Defense que he programat té un disseny clàssic del gènere. El jugador ha de col·locar torretes en un mapa per defensar-se dels enemics que segueixen un camí predefinit. El jugador ha de gestionar les seves vides i l'or per comprar noves torretes. A mesura que el jugador avança en el joc, la dificultat augmenta i els enemics es tornen més forts.

El disseny del joc es basa en l'equilibri entre la gestió de recursos i la presa de decisions estratègiques. El jugador ha de decidir quan comprar torretes i on col·locar-les per obtenir el màxim rendiment.

El joc també inclou un menú de pausa que permet al jugador aturar el joc i reprendre'l en qualsevol moment. Això permet al jugador prendre's un descans per pensar en la seva estratègia o simplement fer una pausa.

En resum, el disseny del joc combina elements de gestió de recursos i estratègia per crear una experiència desafiadora i emocionant per al jugador.

# Parts més rellevants
El joc té cinc classes principals: GameScene, Enemy, Turret, Bullet i PauseMenu.

*  GameScene
> és l'escena principal del joc. Aquesta classe gestiona la lògica del joc, com ara la creació de torretes, enemics i bales, així com la gestió de les vides del jugador i l'or. 

> Així mateix gestiona el nivell actual del joc i augmenta la dificultat a mesura que el jugador avança, es defineixen diverses propietats per mantenir l'estat del joc. Això inclou propietats com _level_ per al nivell actual del joc, _enemiesDefeated_ per al nombre d'enemics derrotats en el nivell actual, _gold_ per a l'or del jugador i _lives_ per a les vides del jugador. També es defineixen propietats per als objectes de text que mostren aquesta informació en pantalla.

>Aquesta classe també defineix diversos mètodes per gestionar la lògica del joc. Això inclou mètodes com _spawnEnemy_ per generar enemics en el camí predefinit, _placeTurret_ per col·locar una torreta en el lloc on el jugador fa clic amb el ratolí i _loseLife_ per reduir les vides del jugador quan un enemic arriba al final del camí.

* Enemy
>Representa un enemic en el joc. Aquesta classe hereta de la classe _Phaser.GameObjects.PathFollower_, que permet als enemics seguir un camí predefinit. També té una propietat _health_ que representa la salut de l'enemic. Quan la salut de l'enemic arriba a zero, l'enemic és derrotat.

>La classe _Enemy_ defineix diversos mètodes per gestionar la seva lògica. Això inclou mètodes com _update_ per moure l'enemic pel camí predefinit i comprovar si ha arribat al final, _takeDamage_ per reduir la salut de l'enemic quan és colpejat per una bala i _hit_ per detectar si l'enemic ha estat colpejat per una bala.

* Turret
>Representa una torreta en el joc. Aquesta classe hereta de la classe _Phaser.GameObjects.Image_, que permet mostrar una imatge de la torreta en el joc. Aquesta classe té un mètode _fire_ que dispara una bala cap a l'enemic més proper dins del seu rang i _findNearestEnemy_ per trobar l'enemic més proper dins del rang de la torreta.

* Bullet
>Representa una bala en el joc. Aquesta classe hereta de la classe _Phaser.GameObjects.Image_, que permet mostrar una imatge de la bala en el joc, té un mètode _fire_ que mou la bala cap al seu objectiu. Quan la bala arriba al seu objectiu, redueix la salut de l'enemic, i _update_ per moure la bala i comprovar si ha arribat al seu objectiu. Si la bala arriba al seu objectiu, es crida al mètode _hit_ de l'enemic per reduir la seva salut.

* PauseMenu
>Representa el menú de pausa del joc. Aquesta classe hereta de la classe _Phaser.Scene_, que permet crear una escena separada per al menú de pausa, té un mètode _resumeGame_ que reprèn l'escena del joc quan el jugador prem el botó "RESUME" o la tecla "P".

# Conclusions i problemes
Aquest treball m'ha servit per a aprofundir mes en Phaser i aprendre noves funcions d'aquest motor web, m'ha paregut una pràctica molt ítil donat que tenim la llibertat de programar el joc que nosaltres volem i gràcies a aixó centrar-nos en un genere que ens agrada i estar mes motivats.

M'agradaria haver començat amb aquesta pràctica abans i poder desenvolupar el joc una mica mes enllà, ja que per falta de temps no he pogut fer tot el que voldria, com nous enemics, diferents torretes, boss fights entre altre idees, igualment confie en aquest estiu desenvolupar el joc una mica mes per poder aprofitar-ho per a portfolio.

En quant a problemes trobats, en la programació majoritariament han sigut problemes a l'hora de no saber com fer les coses per no saber molt de Phaser, però buscant en google he pogut lidiar amb els problemes, el major ha sigut com fer referencies entre classes en altres scripts, pero un cop he trobat com es feia no he tingut mes problemes.

El principal problema ha sigut el treball en equip, donat que el meu company va deixar de contestar-me quan encara quedava un mes per a l'entrega, i he tingut que fer-ho jo tot a soles.

# Manual
Es un tower defense es a dir, els enemic apareixen al principi del recorregut, i has de matar-los abans de que arriben al final, per fer-ho has de colocar torretas que dispares a soles a l'enemic mes proper.

Per colocar una torreta, donar clic en una cel·la buida i tindre 200 d'or.
Quan mates un enemic et donen 10 d'or.
Cada 10 enemics, pases de nivell i augmenta la dificultat, els enemics tenen mes vida i es mouen mes ràpid.
Per pausar el joc donar a la tecla P i per tornar donar a la tecla P o al botó de RESUME.