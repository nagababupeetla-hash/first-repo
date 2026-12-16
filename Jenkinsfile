
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Verify Code') {
            steps {
                sh 'pwd'
                sh 'ls -la'
                sh 'git log -1 --oneline'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'echo "Application build successful"'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                sh 'test -f Jenkinsfile'
            }
        }

        stage('Complete') {
            steps {
                echo 'GitHub to Jenkins pipeline completed!'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline SUCCESS'
        }

        failure {
            echo 'CI Pipeline FAILED'
        }
    }
}
