# Microservice Consulter son compte bancaire

## API
* Commence par `/account`
  * `/create`
  * `/update/{id}`
  * `/delete/{id}`
  * `/customer/{id}` récupérer **tous ** les au comptes du client `id`
  * `/customer/{idCustomer}/account/{idAccount}` récupérer un compte spécifique `idAccount` du client `idCustomer`
  * `/customer/{idCustomer}/type/{accountType}` récupérer tous les comptes en fonction du type `CHEQUE` ou `EPARGNE`

## Particularité
Aucune particularité pour ce microservice.

Juste prendre note qu'il devrait être accessible seulement si l'utilisateur est connecté (via la Gateway) mais comme nous avons rencontré des difficultés à ce niveau là nous ne gérons pas cette vérification. 