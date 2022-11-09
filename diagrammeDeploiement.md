![Diagrame_de_deploiement](https://user-images.githubusercontent.com/81817622/200698400-14ce5ad9-5560-4fe5-9e49-f71f991ee936.png)

        

Nous retrouvons le centre de notre application en haut, qui est l’application mobile. A noter que nous possédons aussi un site internet, qui pourrait être représenté de la même façon. A partir de cette application mobile, nous avons accès aux différents modules disponibles au sein de cette dernière. En temps qu’utilisateur, nous retrouverons les modules colorés en vert. 
Les cercles bleus représentent l’appel d’un API permettant de gérer les phases de mailing, lorsqu’un utilisateur crée un compte ou qu’une facture est envoyée par exemple. 

Ce système de mailing permet de récupérer les requêtes et de former le mail qui en résout. Par la suite, le logiciel de boîte mail de la company est utilisé pour envoyer le mail à l’utilisateur concerné. 

Par la suite, en rouge, nous retrouvons l’utilisation d’API, pour accéder aux bases de données par exemple. Nous retrouvons plusieurs bases de données. Nous ne voulons pas mettre l’intégralité des informations des utilisateurs dans une même base de données, pour plusieurs raisons. Premièrement, celà allongerait le temps d’exécution des requêtes pour accéder à une donnée précise. De plus, si une base de donnée dysfonctionne, les autres sont toujours accessibles, limitant donc la “casse”. Nous pouvons aussi apercevoir plusieurs exemples sur chaque base de données. Effectivement, pour une question de maintenance ainsi que de sécurité, nous avons pris la décision de volontairement créer de la redondance au sein des données en dupliquant ces dernières. 

Dernièrement, nous avons utilisé un “database manager”. En effet, la quantité de données traitées par les API au sein des différentes bases de données peuvent être extrêmement volumineuses. Pour ce faire, le “database manager” va permettre, avec l’utilisation de tokens, d’accéder plus rapidement aux données qui sont stockées. 
