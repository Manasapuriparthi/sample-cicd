pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                bat 'docker build -t flask-app .'
            }
        }

        stage('Test') {
            steps {
                bat 'python -m pytest'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker stop flask-container || exit 0'
                bat 'docker rm flask-container || exit 0'
                bat 'docker run -d -p 5000:5000 --name flask-container flask-app'
            }
        }
    }
}