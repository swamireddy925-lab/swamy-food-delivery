pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading food delivery project'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t swamy-food-delivery:latest .'
            }
        }
    }
}
