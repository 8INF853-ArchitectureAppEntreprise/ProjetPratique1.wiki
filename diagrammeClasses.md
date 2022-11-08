# Préambule

Afin de mieux comprendre comment les classes suivantes ont été crées il est préférable d'avoir lu [la partie sur l'architecture retenue](Architecture)

# Les entités
* Cette couche est la couche centrale et ne dépend d'aucune autre couche
* Il s'agit des objets métier de base, qui encapsulent les données et la logique métier

![entite](https://user-images.githubusercontent.com/24873705/200330434-63f08f4a-a29d-4610-a020-6d47020e9cd5.png)

# Communication avec les modules externes
![adapter](https://user-images.githubusercontent.com/24873705/198414717-4fc934b8-67fa-40b8-aaef-2476d51dfe76.png)

Pour envoyer des mails où persister des informations en base de données nous allons utiliser des librairies externes. Afin de protéger le coeur de notre application la communication avec la librairie externe se fera à travers un adaptateur.  
Nous avons choisis cette solution car :
* Si la librairie externe utilisée modifie son interface alors seule la classe Adaptateur devra être adaptée. La classe `SendMail` reste inchangée
* Si nous décidons d'utiliser une autre librairie qui ne respecte pas les interfaces JDBC ou SMTP alors seule la classe Adaptateur devra être adaptée. La classe `SendMail` reste inchangée
* **Ainsi avec cette option, le coeur restera inchangé quelque soit les choix et directive sur les librairies externes**



# Les UseCases
## Identification des UseCases
Le diagramme [BPMN](Diagrammes) créé lors de la précédente itération nous permet d'identifier facilement les cas d'utilisation : 
* Gérer les factures
* Créer un compte
* Utiliser un compte
* Créer des transfert d'argent

## Architecture générale d'un UseCase
Tous les cas d'utilisation : 
* Implémentent une interface
* Communiquent avec leur entité
* Demandent à la base de données de récupérer cette entité
* Sont commandés par un Contrôleur
L'objectif est de n'avoir que des dépendances vers l'intérieur : Contrôleur --> UseCase --> Entity

## Service Facture
![factureService](https://user-images.githubusercontent.com/24873705/200336971-eb24792e-8034-461c-890e-aefe18b817e6.png)


Le cas d'utilisation `FactureService` doit permettre de :
* Créer une facture (_C_)
* Lire une facture (_R_
* Editer une facture (_U_)
* Exclure une facture (_D_)
* Envoyer un mail pour informer du statut de la facture
* Payer une facture :

### Payer une facture
Est une action un peu plus complexe et nécessite d'ordonner les action à réaliser. Et si une des étapes échoue nous devons arrêter le processus
1. Bloquer le compte de payeur
2. Débiter le compte du payeur
3. Créditer le compte du destinataire
4. Envoyer un mail

Ainsi, une bonne solution serait d'utiliser une chaine de responsabilité pour ces actions

![factureServiceHandler](https://user-images.githubusercontent.com/24873705/200183184-a09e0be7-c004-4ae3-b0c9-77fdf4a30d14.png)


## Service création d'un compte
La création d'un compte va se faire dans un service à part. Un deuxième service `CompteService` permettra d'administrer le compte.

![CreateCompteService](https://user-images.githubusercontent.com/24873705/200337005-7549ebc6-170b-49f8-8d09-cd1dd61554f2.png)


### Validation des données
Les données doivent être valides. Précédemment nous voulions créer nos propres `Validator` en suivant un patron Stratégie mais vous nous avez conseillez de voir s'il existe des librairies. Nous allons donc opter pour cette solution.
Étant donné, que nous devons fournir les "regex" permettant la validation nous allons créer des classes dans le coeur de notre application nommées `ConstraintValidator`

### Validation du compte
Nous avons une contrainte que le compte doit être validé par mail. Ainsi on peut définir deux états dans l'énumération `Attente`, `Valide`. Ce qui permettra par la suite de stockée en base de données cette état et ne donner l'accès au compte seulement si l'état est égal à `Valide`

## Service utilisation d'un compte
Ce deuxième service permet d'administrer le compte : éditer des informations, le supprimer, se connecter, etc ...

![CompteService](https://user-images.githubusercontent.com/24873705/200337043-6439e001-2ff2-4dd6-a317-daff8a123c49.png)


On y retrouve `ConstraintValidator` qui permettra ici de :
* Vérifier si le mot de passe saisi et identique au mot de passe en base de données
* De vérifier en cas d'update du compte si les informations sont correctes

## Service transfert d'argent

![transactionService](https://user-images.githubusercontent.com/24873705/200337106-d7d69e1c-5524-4689-97ab-df29e5bab632.png)

Une transaction est liée :
* Au compte de l'émetteur
* Et on doit spécifier le destinataire qui est aussi un `Compte`

# Diagramme de classe global
Afin de simplifier la lecture, nous n'avons pas représenté :
* l'ensemble des flèches entre les `Service` et les `Repository`
* l'ensemble des interfaces `Repository`
* l'ensemble des DTOs
* les énumérations
* la chaine de responsabilité pour le service `FactureService`
* l'utilisation des librairies externe JDBC et SMTP

![globale](https://user-images.githubusercontent.com/24873705/200336389-06cb78dd-d0cc-43d1-bf84-dab99d47bb3c.png)

