# Microservice Consulter son compte bancaire

## API
* Commence par `/account`
  * `/create`
  * `/update/{id}`
  * `/delete/{id}`
  * `/customer/{id}` récupérer **tous ** les au comptes du client `id`
  * `/customer/{idCustomer}/account/{idAccount}` récupérer un compte spécifique `idAccount` du client `idCustomer`
  * `/customer/{idCustomer}/type/{accountType}` récupérer tous les comptes en fonction du type `CHEQUE` ou `EPARGNE`