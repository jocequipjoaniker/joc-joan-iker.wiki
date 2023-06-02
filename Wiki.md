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
>Representa una bala en el joc. Aquesta classe hereta de la classe _Phaser.GameObjects.Image_, que permet mostrar una imatge de la bala en el joc, té un mètode _fire_ que mou la bala cap al seu objectiu. Quan la bala arriba al seu objectiu, redueix la salut de l'enemic, i `update` per moure la bala i comprovar si ha arribat al seu objectiu. Si la bala arriba al seu objectiu, es crida al mètode _hit_ de l'enemic per reduir la seva salut.

* PauseMenu
>Representa el menú de pausa del joc. Aquesta classe hereta de la classe _Phaser.Scene_, que permet crear una escena separada per al menú de pausa, té un mètode _resumeGame_ que reprèn l'escena del joc quan el jugador prem el botó "RESUME" o la tecla "P".