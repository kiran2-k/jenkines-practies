pipeline {

    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
            url: 'https://github.com/kiran2-k/jenkines-practies.git'
            }
        }


        stage('Build Docker Image') {
            steps {
                bat 'docker build -t jenkins-demo .'
            }
        }


        stage('Run Container') {
            steps {
                bat '''
                docker stop jenkins-demo-container || exit 0
                docker rm jenkins-demo-container || exit 0
                docker run -d --name jenkins-demo-container -p 8081:80 jenkins-demo
                '''
            }
        }
    }
}