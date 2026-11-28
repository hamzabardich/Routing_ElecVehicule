pipeline {
    agent any

    tools {
        jdk 'JDK25'
    }

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Verification') {
            steps {
                sh 'java -version'
                sh 'git --version'
                sh 'chmod +x mvnw'
                sh './mvnw -version'
            }
        }

        stage('Build') {
            steps {
                sh './mvnw clean compile'
            }
        }

        stage('Tests') {
            environment {
                SPRING_DATASOURCE_URL = 'jdbc:postgresql://ev_database:5432/ev_routing'
                SPRING_DATASOURCE_USERNAME = 'postgres'
            }

            steps {
                withCredentials([
                    string(
                        credentialsId: 'postgres-password',
                        variable: 'SPRING_DATASOURCE_PASSWORD'
                    )
                ]) {
                    sh './mvnw test'
                }
            }

            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
