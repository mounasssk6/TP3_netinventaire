# TP3_netinventaire
Q1
La méthode est GET, le chemin /netinventaire/formulaire.html, l'en-tête Host est localhost, le code d'état 200 OK et le Content-Type text/html.

Q2
L'attribut action="ajouter.php" indique le script qui reçoit les données quand on clique sur « Ajouter ». L'attribut method="POST" indique que les données voyagent dans le corps de la requête et non dans l'URL. L'attribut name donne le nom de chaque champ, qui devient la clé du tableau $_POST. Un champ sans name n'est pas envoyé.

Q3
Les champs sont transmis en paires champ=valeur séparées par le caractère &, avec les caractères spéciaux encodés :
nom=SW-TEST-01&type=Commutateur&adresse_ip=10.0.9.11&site=Dakar
L'en-tête qui annonce ce format est Content-Type: application/x-www-form-urlencoded.

Q4
Un ajout modifie la base. GET sert à lire : ses données apparaissent dans l'URL, l'historique et les journaux, et recharger l'adresse peut rejouer l'action. POST place les données dans le corps de la requête et sert à créer ou modifier. Avec $_GET, le script ne reçoit rien, car le formulaire envoie toujours en POST : une ligne vide est insérée. $_POST a ensuite été rétabli.

Q5
Le navigateur propose de renvoyer le formulaire. Si on accepte, la même requête POST est rejouée. Comme la colonne adresse_ip est UNIQUE, MariaDB refuse et affiche une erreur d'entrée en double (Duplicate entry).

Q6
Pour C.1, la requête est :
INSERT INTO equipements (nom, type, adresse_ip, site) VALUES ('AP-TEST-03', 'Point d'accès', '10.0.9.11', 'Dakar')
Pour C.2, la requête est :
INSERT INTO equipements (nom, type, adresse_ip, site) VALUES ('SW-TEST-04', 'Commutateur', '10.0.9.12', 'Dakar'), ('INTRUS', 'Routeur', '6.6.6.6', 'X')
La donnée devient du code à l'endroit où son apostrophe ferme la chaîne SQL. En C.1, cela provoque une erreur de syntaxe ; en C.2, cela ajoute une deuxième ligne.

Q7
La requête est :
SELECT nom, type, adresse_ip, site FROM equipements WHERE site = '' OR '1'='1'
L'apostrophe ferme la chaîne vide, puis OR '1'='1' ajoute une condition toujours vraie. Tous les équipements sont donc retournés.

Q8
Le script est stocké dans la base MariaDB du serveur, dans la colonne nom. Il s'exécute dans le navigateur du visiteur qui ouvre liste.php. La victime est le visiteur.

Q9
Non. Pour MariaDB, le script est une donnée valide, enregistrée telle quelle. C.4 est traité par la fonction htmlspecialchars(), à l'affichage : le script s'affiche comme du texte au lieu de s'exécuter.

Q10
ajouter.php retourne le code 302 (Found) avec l'en-tête Location: liste.php. Le navigateur fait alors une requête GET vers liste.php. F5 recharge seulement la liste, sans renvoyer le formulaire ni provoquer d'erreur de doublon.

Q11
Un lien supprimer.php?id=3 supprimerait par un simple GET : visiter l'adresse, ou un robot qui suit le lien, suffirait à effacer la donnée. Avec POST, il faut envoyer le formulaire, et supprimer.php refuse les autres méthodes. Un jeton anti-CSRF serait un complément.

Q12
config.php contient les paramètres de connexion et crée la connexion ; tous les scripts l'incluent. On modifie ainsi un seul endroit, et le fichier est protégé hors de la racine web. Avec plusieurs scripts, chaque fichier a un seul rôle : le code est plus lisible, plus facile à tester et à corriger.

Q13
Côté PHP, il faut modifier dans /var/www/config/config.php la ligne $host = "localhost"; en y mettant l'adresse de la machine qui héberge MariaDB. Côté MariaDB, il faut accepter les connexions réseau (bind-address), ouvrir le port 3306, autoriser le compte netinv_app depuis l'adresse du serveur web et avoir la base netinventaire sur cette machine.
