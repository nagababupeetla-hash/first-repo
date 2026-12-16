pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Verify Files') {
            steps {
                sh 'ls -la'
                sh 'test -f Dockerfile'
                sh 'test -f index.html'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-web:2.0 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f devops-web || true'
            }
        }

        stage('Deploy Container') {
            steps {
                sh 'docker run -d --name devops-web -p 127.0.0.1:8081:80 devops-web:2.0'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost:8081'
            }
        }
    }

    post {
        success {
            echo 'Docker application deployed successfully!'
        }

        failure {
            echo 'Docker deployment failed!'
        }
    }
}
