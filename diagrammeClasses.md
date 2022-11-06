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

* Au vu du diagramme BPMN on où remarque un enchainement d'action menant soit à la suite du processus soit à l'échec  
* On peut ainsi modéliser les actions par un ensemble de Pipeline  
* Et comme les étapes de la pipeline peut être amenées à évoluer dans le futur  
* Le design pattern [Chaîne de responsabilité](https://refactoring.guru/fr/design-patterns/chain-of-responsibility) nous offre une solution pour notre conception  

### Création d'un compte
![accountCreation](https://user-images.githubusercontent.com/24873705/198415200-fa308907-20a8-4542-8e19-7717234ac41d.png)

