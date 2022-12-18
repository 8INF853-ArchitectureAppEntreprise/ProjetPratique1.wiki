# Preuve de concept

## Nombre de transactions
Dans cette preuve de concept nous souhaitons regarder combien de temps il faut pour créer 10 000 comptes bancaire à un utilisateur.

### Configuration

Pour ce faire nous avons :
* Créer un utilisateur `id=1`
* Coder un script `bash` permettant d'envoyer 10000 requêtes à l'API.
A noter qu'on envoie directement sur le port 8081 et non 8080 pour éviter de perdre du temps sur la redirection de la _gateway _(port 8080)
```bash
#!/bin/bash

name="mon super compte 0"
i=0

start=`date +%s`
while [ $i -lt 10000 ]
do
	json='{"idCustomer":"1","name": "'$name'","accountType":"EPARGNE" }'
	i=$[$i+1]
	name="mon super compte $i"
	
	curl -s -X POST -H "Content-Type: application/json" -d "$json" http://localhost:8081/account/create
done

end=`date +%s`
runtime=$((end-start))
printf  "\n\nTIME : $runtime secondes"
``` 

* Le contenu à envoyer est dans un fichier json.
A noter que le `name` est généré par le script bash
```json
{
    "idCustomer": 1,
    "name": "change à chaque tour",
    "accountType": "EPARGNE"
}
```

### Lancement

Un fois la configuration terminée :
* Il faut lancer le `jar` préalable compilé avec toutes les dépendances (`bankaccount-0.0.1-SNAPSHOT-jar-with-dependencies.jar`)
* Exécuter le script

### Résultat
Il nous aura fallu **953 secondes** soit 16 minutes pour réaliser ceci.  
On remarque donc que ce n'est pas viable pour une application bancaire. Une solution serait peut-être de mettre en place plusieurs Dockers avec un LoadBalancer qui redirigerais les requêtes.  
De plus, il faudrait également analysé l'outil utilisé pour la gestion des données (Postgres) pour voir si lui aussi ne ralentit pas les transactions sql.