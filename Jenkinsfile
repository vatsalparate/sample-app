pipeline {
    agent any
    environment { IMAGE = "sample-app" }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Test') {
            steps { sh 'test -f index.html && grep -q "<h1>" index.html' }
        }
        stage('Build Image') {
            steps { sh 'docker build -t $IMAGE:${BUILD_NUMBER} -t $IMAGE:latest .' }
        }
        stage('Remove Old Container') {
            steps { sh 'docker rm -f sample-app || true' }
        }
        stage('Deploy') {
            steps { sh 'docker run -d --name sample-app -p 3000:80 $IMAGE:latest' }
        }
    }

    post {
        success { echo 'Pipeline succeeded' }
        failure { echo 'Pipeline failed' }
    }
}
