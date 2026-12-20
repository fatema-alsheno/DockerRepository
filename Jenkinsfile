pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t fatema-nginx:latest .'
            }
        }

        stage('Test Image') {
            steps {
                sh 'docker run --rm fatema-nginx:latest nginx -t'
            }
        }
    }
}
