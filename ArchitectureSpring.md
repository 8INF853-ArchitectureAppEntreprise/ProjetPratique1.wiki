# Architecture mise en place
Nous avons mis en place une architecture microservices avec au total 3 services :
* L'authentification (création et connexion)
* La consultation de son compte
* La gestions des transactions bancaires

Au quel on peut rajouter un microservice pour :
* La gestion du routage (Gateway)

## Librairies
Pour abstraire et simplifier le développement nous utilisons :
* Spring Boot
* Spring Web
* Spring Cloud Security, pour l'authentification
* Spring Cloud Gaweway, pour gérer la connexion à un seul endroit (mais nous n'avons pas totalement réussit)

## Diagramme
Le diagramme suivant permet de comprendre l'architecture mise en place

![image](https://user-images.githubusercontent.com/24873705/206878540-b52dffef-25e8-49f2-8931-d02fc926b6cb.png)

### Objectif de la Gateway
La Gateway a pour rôle de vérifier si l'utilisateur est authentifié avant d’accéder à son compte ou de faire une transaction.  
Ainsi, la Gateway bloque toute les requêtes non authentifiée.

Pour s'authentifier :
* L'utilisateur appelle `localhost:8080/customer/login` est donne ses identifiants (email + mot de passe)
* La Gateway redirige le trafic vers `localhost:8083/customer/login` (qui accessible sans être connecté)
* Le contrôleur va demander la vérification des informations et si l'utilisateur est connu on retourne un Jeton JWT

Nous nous sommes arrête à cette étape par manque de connaissances et de temps. Nous notons ci-dessous le travail à effectuer pour le bon déroulement :
* Quand un utilisateur va vouloir accéder à une ressource protégée par exemple `localhost:8080/account/customer/1`
* Il doit transmettre son Jeton JWT à la Gateway
* La Gateway doit vérifier si le jeton est valide auprès de `localhost:8080/customer/validateToken?token=`
* Si le jeton est valide alors la Gateway laisse passer le trafic vers `localhost:8081/account/customer/1`

## Organisation de chaque microcontroleur
Comme présenté dans le PP2 nous travaillons avec une architecture Port/Adapter permettant de bien distinguer les couches, comme le montre l'image ci-dessous.

![image](https://user-images.githubusercontent.com/24873705/206878830-48fd72a5-fa1c-4e01-8054-f134ff774b27.png)

Ainsi, nous organisons nos microservices en reprenant les découpages précédents 

![image](https://user-images.githubusercontent.com/24873705/206878898-85f1bbe4-7abf-472f-9ca4-159241f7298d.png)
 

