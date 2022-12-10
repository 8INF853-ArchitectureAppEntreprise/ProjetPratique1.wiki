# MicroService Auhentification

## API
* `/customer/register`
* `/customer/login`
* `/customer/validateToken`

## Package Security
En plus des packages classique `Domain`, `UseCase`, `Controller` et `Persistance` nous avons un package qui permet la gestion des tokens JWT.

![image](https://user-images.githubusercontent.com/24873705/206879005-f2ad1096-9ae2-489d-887f-257e6a7602b1.png)

Pour être honnêtes, nous avons compris la théorie derrière le mécanisme mais le code des trois classes est fortement inspiré de tutoriel, nous l'avons juste adapté pour qu'il soit relié à la base de données.