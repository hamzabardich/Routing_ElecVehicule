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
                DB_HOST = 'ev_database'
                DB_USERNAME = 'postgres'
                DB_PASSWORD = credentials('postgres-password')
            }

            steps {
                sh './mvnw test'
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
