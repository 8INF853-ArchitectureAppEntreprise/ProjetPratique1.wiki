# Validation des données

Au départ, nous voulions créer notre propres systèmes de validation avec un patron Stratégie mais vous nous avez conseillé de regarder des librairies existantes. Ainsi, spring boot fournie une _starter validation_ rajoutant une sur-couche à Hibernate qui va aussi nous aider à valider nos données.

En effet, les validations primaires : ID unique, Not NULL, etc ... seront facilement implémentable par Hibernate.  
Tandis que les validations : IsEmail, etc ... seront prise en charge par Spring Boot Starter Validation

Dans le cas où des validations plus complexes doivent être écrite, nous serons capable d'écrire nos propres classes.