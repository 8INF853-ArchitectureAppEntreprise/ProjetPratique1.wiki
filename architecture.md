# Architecture retenue

Notre architecture s'inspire fortement de la _Clean Architecture_ et de l'_architecture hexagonale_.

Le schéma suivant montre des différentes entités qui vont intervenir dans des applications suivant cette architecture.

![](https://cdn-media-1.freecodecamp.org/images/lbexLhWvRfpexSV0lSIWczkHd5KdszeDy9a3)

# Les objectifs de cette architecture
## Les entités
Nous devons préserver les entités de toute altération. Elles sont le coeur de notre application et ne doivent communiquer qu'entres-elle. En effet, les entités n'ont pas connaissance de comment elles vont être utilisée. Ce sont par définition des objets autonomes.

## Les UseCase
Ils sont utilisés par une ou plusieurs entités pour réaliser une action. Ils permettent la coordination des entités entres-elles afin de fournir un résultat à l'utilisateur. Les UseCase peuvent être lié à des librairies. Par exemple pour enregistrer une nouvel utilisateur l'UseCase devra s'assurer de sa persistance.

Dans notre application, le diagramme BPMN nous permet d'identifier facilement quels seront ces cas d'utilisation

## Les librairies
Le coeur de l'application doit être indépendant des point d'entrée et des points de sortie (les librairies). En effet, si une librairie change ou que ses méthodes changent notre coeur lui ne doit pas être impacté.
Dans ce but, afin de communiquer avec une librairie nous allons utiliser les ports/adaptateurs. Par exemple, nous n'allons pas directement appeler les méthodes d'une librairie JDBC mais passé par un adaptateur qui lui enverra les requêtes.

Nous assurons ainsi l'indépendance du coeur

# Pourquoi avoir choisie cette architecture

Cette architecture se base sur le principe **separation of responsibilities** en séparer les classes en composants qui peuvent être modifiés indépendamment des autres composants. 
L'objectif est donc d'avoir une architecture :
* facilement testable
* facilement maintenable
* facilement évolutive
* Indépendante des modules internes (UI, database, etc ...)

En effet, si on souhaite changer une librairie cela n'impactera pas le coeur de l'application (comme expliqué dans la partie Les librairies).
De même cette architecture ce base sur des communications qu'avec des interfaces, ainsi nous aurons une inversion et une injection de dépendances qui permettra facilement de créer des bouchons (stubs) pour nos tests.

# Conclusion

Ainsi, cette architecture correspond parfaitement aux enjeux décrits dans l'introduction.