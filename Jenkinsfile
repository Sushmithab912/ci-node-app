pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/Sushmithab912/ci-node-app.git'
            }
        }
        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }
        stage('Run Application') {
            steps {
               bat 'node app.js'
            }
        }
         stage('Run Tests') {
            steps {
               bat 'node test'
            }
        }
    }
    post {
        success {
            echo 'CI Pipeline Success'
        }
        failure{
            echo 'CI Pipeline Failure'
        }
    }
}