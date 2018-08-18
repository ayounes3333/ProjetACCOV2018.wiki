Welcome to the ProjetACCOV2018 wiki!
### Première méthode
On a plusieurs caménéons qui vont se connecter à un seul Agora.

Dans l'Agora on va créer une liste pour les caménéons et une autre pour les mails, et un thread match qui sera responsable de prendre deux caménéons de la liste (on va utiliser la technique FIFO pour eviter la famine).

Quand l'Agora accepte un caménéon, on l'ajoute dans la liste des caménéons et on crée un thread caménéon. Puis il fait "notify()" pour le thread match qui est en état "wait()". Quand le thread match sera reveillé il doit verifier si la liste des caménéons est vide ou si elle contient seulement un caménéon dans ces deux cas il doit attendre. 

Le thread match après avoir ajouté un couple de caménéons dans la liste des mails, il fait notify() a ce couple pour commencer son travail (changer leur couleur). En plus il crée un thread delete (initialement il a 2 wait() chaque wait est attendu d'un caménéon) pour chaque mail.

Quand le couple des caménéons terminent leur travail chacun d'eux fait un notify() au thread delete pour que ce dernier enlève le mail de la liste des mails. 

Enfin ces 2 caménéons seront rajoutés à la liste des caménéons et le processus se répète.

### Deuxième méthode:
Chaque caménéon a deux thread, un pour écouter: le thread listen et un autre pour envoyer des broadcasts demande de connection: le thread send.

Quand le caménéon accepte une demande de connection il envoie au deuxième caménéon qu'il a accepté son invitation et il attend son acquittement. Quand il reçoit l'acquittement il verifie si c'est un rejet ou pas, et il verifie l'ID du caménéon(pour respecter l'équité à chaque fois qu'un caménéon rencontre un autre il enregistre son Id, comme ça la rencontre suivante ne sera pas avec le même caménéon).

Si on n'a pas de rejet, cad si la connection est établie entre les deux le thread send fait un wait() et l'ID du caménéon est enregistré. Chaque caménéons change la couleur.

Quand les caménéons se terminent ils font un notify() au thread send. Le processus se répète.
