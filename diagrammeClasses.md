# Diagramme de classes

## Stratégie pour valider les données
![dataValidator](https://user-images.githubusercontent.com/24873705/198295471-d00df49f-5ad9-4cfb-a156-c3444a914de1.png)

Pour de nombreuses user-story l'une des premières étapes est de valider les données renseignées par l'utilisateur.  
Il y a plusieurs algorithme à définir pour cette action. Donc le patron Stratégie répond à cette problématique

## Les entités
* Cette couche est la couche centrale et ne dépend d'aucune autre couche
* Il s'agit des objets métier de base, qui encapsulent les données et la logique métier

![entite](https://user-images.githubusercontent.com/24873705/200181355-5744cfaa-78c6-416b-89d0-601d03cab571.png)


## Communication avec les modules externes
![adapter](https://user-images.githubusercontent.com/24873705/198414717-4fc934b8-67fa-40b8-aaef-2476d51dfe76.png)

Pour envoyer des mails où persister des informations en base de données nous allons utiliser des librairies externes. Afin de protéger le coeur de notre application la communication avec la librairie externe se fera à travers un adaptateur.  
Nous avons choisis cette solution car :
* Si la librairie externe utilisée modifie son interface alors seule la classe Adaptateur devra être adaptée. La classe `SendMail` reste inchangée
* Si nous décidons d'utiliser une autre librairie qui ne respecte pas les interfaces JDBC ou SMTP alors seule la classe Adaptateur devra être adaptée. La classe `SendMail` reste inchangée
* **Ainsi avec cette option, le coeur restera inchangé quelque soit les choix et directive sur les librairies externes**



## Les UseCases

Tous les cas d'utilisation : 
* Implémentent une interface
* Communiquent avec leur entité
* Demandent à la base de données de récupérer cette entité
* Sont commandés par un Contrôleur
L'objectif est de n'avoir que des dépendances vers l'intérieur : Contrôleur --> UseCase --> Entity

### Payer une facture
![factureService](https://user-images.githubusercontent.com/24873705/200181506-23b64bf8-0bf1-4c4f-9f05-6353bbad714f.png)

Le cas d'utilisation `FactureService` doit permettre de :
* Créer une facture (_C_)
* Lire une facture (_R_
* Editer une facture (_U_)
* Exclure une facture (_D_)
* Envoyer un mail pour informer du statut de la facture
* Payer une facture :

#### Payer une facture
Est une action un peu plus complexe et nécessite d'ordonner les action à réaliser. Et si une des étapes échoue nous devons arrêter le processus
1. Bloquer le compte de payeur
2. Débiter le compte du payer
3. Créditer le compte du destinataire
4. Envoyer un mail

Ainsi, une bonne solution serait d'utiliser une chaine de responsabilité pour ces actions

![factureServiceHandler](https://user-images.githubusercontent.com/24873705/200183184-a09e0be7-c004-4ae3-b0c9-77fdf4a30d14.png)




