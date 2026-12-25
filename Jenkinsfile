
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Alaa-Rami/DevOps-AppGestionDesProjets'
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'mvn clean compile'
                }
            }
        }

        stage('Tests') {
            steps {
                dir('backend') {
                    withCredentials([string(credentialsId: 'db-password', variable: 'DB_PASSWORD')]) {
                        withEnv(['SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/test_db?createDatabaseIfNotExist=true&sslMode=DISABLED&allowPublicKeyRetrieval=true']) {
                            sh 'mvn test'
                        }
                    }
                }
            }
        }
    }
}
