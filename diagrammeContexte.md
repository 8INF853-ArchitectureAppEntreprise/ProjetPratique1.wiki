![Diagramme de context](https://user-images.githubusercontent.com/76103245/200698281-03275405-2819-4b7a-b78a-84b74a2152ca.jpg)

Sur ce diagramme, nous pouvons avoir une vue générale du fonctionnement de l'application PrixBanque.

Nous pouvons voir que le client peux communiquer avec la page web ou l'application mobile PrixBanque dans le but de gérer son compte ( Gérer ses facture et virements, consulter son solde et valider une opération)
Une fois l'action du client effectué, la page web ou l'application mobile vient communiquer avec l'API de notre projet pour lui communiquer les modifications.
Cette API, communique avec la banque centrale dans le but de savoir si l'opération voulu est permise ou non. Elle communique aussi avec le serveur qui gère les interactions entre la base de donnée et l'API.
Le serveur vient donc communiquer les changements à la base de donnée ou vient cherché des informations nécessaire. La base de donnée lui renvoi ainsi les donnée demandé qui sont ensuite communiqué à l'API.
Lors de la création d'un compte, pour augmenter la sécurité de notre système, un mail est envoyé à l'utilisateur. Pour se faire, l'API vient communiquer l'envoi du mail au service de mailing qui transmet le mail au nouveau client.