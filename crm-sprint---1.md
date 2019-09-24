# Crm
​
## Pour ce sprint :
* Nous voulons pouvoir sauvegarder tous les clients sous format Json. Il faut cliquer sur le bouton “choisir un fichier" et choisir le fichier. Il faut ensuite cliquer sur “charger le fichier”. Nous récupérons tous les clients contenus dans le Json. Chaque client est enregistré avec ses données dans notre BDD. Pour pouvoir ajouter les clients dans la base de données, il faut aller sur le lien suivent : http://crm/api/update_db . 

* En tant que Crm, nous voulons pouvoir envoyer tous les clients. Nous récupérons tous les clients de la BDD, puis nous créons un Json récupérable via le WebService suivant : http://crm/api/data
* En tant que Crm, nous voulons pouvoir envoyer un client précis. Nous récupérons le champs 'id client' correspondant dans le WebService suivant : http://crm/api/data/id où id est l'identifiant du client demandé. Nous parcourons notre BDD afin de le trouver. Une fois le client trouvé, nous créons un Json que nous envoyons. Si le client n’est pas trouvé, nous renvoyons une erreur 404 avec message d'erreur.
