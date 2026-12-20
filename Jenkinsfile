pipeline {
    agent { label 'docker' }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t fatema-nginx:latest .'
            }
        }

        stage('Verify Image') {
            steps {
                sh 'docker images fatema-nginx'
            }
        }

        stage('Test Nginx') {
            steps {
                sh 'docker run --rm fatema-nginx:latest nginx -t'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image built and tested!'
        }

        failure {
            echo 'FAILED: Check console output.'
        }
    }
}
