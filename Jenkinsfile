pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/ASHISH1452/-prt-devops-project.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t prt-nginx-app:latest app/'
            }
        }
    }
}
