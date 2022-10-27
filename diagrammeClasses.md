# Diagramme de classes

## Stratégie pour valider les données
![dataValidator](https://user-images.githubusercontent.com/24873705/198295471-d00df49f-5ad9-4cfb-a156-c3444a914de1.png)

Pour de nombreuses user-story l'une des premières étapes est de valider les données renseignées par l'utilisateur.  
Il y a plusieurs algorithme à définir pour cette action. Donc le patron Stratégie répond à cette problématique

## Communication avec les modules externes
![dataValidator](https://user-images.githubusercontent.com/24873705/198326806-9d716b37-6c2b-4b9e-9c81-5a45dd21b7dc.png)

Pour envoyer des mails où persister des informations en base de données nous allons utiliser des librairies externe. Afin de protéger le coeur de notre application la communication avec la librairie externe se fera à travers un adaptateur.  
Nous avons choisis cette solution car :
* Si la librairie externe utilisée modifie son interface alors seule la classe Adaptateur devra être adaptée. La classe `SendMail` reste inchangée
* Si nous décidons d'utiliser une autre librairie qui ne respecte pas les interfaces JDBC ou SMTP alors seule la classe Adaptateur devra être adaptée. La classe `SendMail` reste inchangée
* **Ainsi avec cette option, le coeur restera inchangé quelque soit les choix et directive sur les librairies externes**