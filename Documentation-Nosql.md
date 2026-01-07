# Jeu de base
Nous avons décidé d’utiliser un jeu de plateforme déjà existant dans Unity afin de pouvoir y ajouter plusieurs fonctionnalités, notamment la gestion d’une base de données.  

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/7a5b66d2-4eb0-494b-991e-5ff4bc1ee93e" />  

Le plateformer de base est déjà très complet : il comprend un niveau existant, un système de gemmes, un système d’ennemis, ainsi que la gestion du joueur (déplacements, sauts, élimination des ennemis, récupération des gemmes, etc.), ainsi qu’un système de mort du personnage (contact avec un ennemi ou chute dans le vide).  

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/4f13dd0b-2cbb-40ad-9fb2-86533d237c0a" />

 
Le jeu inclut également des animations pour le personnage, les sprites du joueur, des gemmes et des ennemis, ainsi que le décor du niveau et les différentes composantes telles que les plateformes.

## Commandes
Le personnage peut se déplacer avec A ou ← pour aller à gauche, D ou → pour aller à droite, et la barre espace pour sauter.  

# Améliorations réalisées par notre équipe

* Ajout d’un menu de démarrage permettant de récupérer le nom du joueur pour l’enregistrement dans la base de données.  
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6610d7ca-6b38-43fe-9308-c2863a4707a2" />
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/1542d0e4-7605-4735-8bed-045ce4e48111" />

* Mise en place d’un système de score et d'un timer.
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/d4ef1865-788f-4ddb-9e6a-8b5e7d055972" />

* Intégration d’une base de données Redis afin de sauvegarder les scores des joueurs à la fin d’un niveau.  
http://localhost:7379/GET/stats:Nomdujoueur

* Mise en place d’un leaderboard des scores  
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/ae36fd49-0736-4a81-afca-5c05d4010d20" />

Pour consulter les scores :  
http://localhost:7379/ZRANGE/leaderboard/0/-1/WITHSCORES

Pour ajouter manuellement un score à des fins de test :  
http://localhost:7379/ZADD/leaderboard/"score"/"nom"

Ajout d’un panneau pour informer le joueur que le niveau est terminé    
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6b975c92-68bb-4e40-8750-a4f3f7dd8c79" />




