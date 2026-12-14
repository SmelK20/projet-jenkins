pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Tests') {
            steps {
                bat 'python -m pytest -v'
            }
        }

        stage('Build') {
            steps {
                echo 'Build reussi'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploiement termine'
            }
        }
    }
}