# Jenkins et Maven
Nous avons décidé de mettre en place une CI via Jenkins.
Après avoir installer et configurer le projet, nous créons un `Jenkinsfile` très simple reprenant le cycle Maven:
- Compilation
- Test
- Installation

On pourrait rajouter facilement les étapes suivantes :
- _Déploiement_, mais il nous faut un _remote repository_ pour partager notre projet avec les autres développeurs
- _Docker_, en mettant en place un système de conteneur pour rendre notre projet facilement déployable


Ci-dessous le `Jenkinsfile` actuel
```groovy
pipeline {
    agent any
    stages {
        stage ('Compile Stage') {

            steps {
                withMaven(maven : 'maven_3_8_6') {
                    bat 'mvn clean compile'
                }
            }
        }

        stage ('Testing Stage') {

            steps {
                withMaven(maven : 'maven_3_8_6') {
                    bat 'mvn test'
                }
            }
        }


        stage ('Intalling Stage') {
            steps {
                withMaven(maven : 'maven_3_8_6') {
                    bat 'mvn install'
                }
            }
        }
    }
}
```

## Exemple de build

![image](https://user-images.githubusercontent.com/24873705/207201111-7fabc84d-cd76-459d-b155-1db8c6bb635d.png)
