pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code downloaded from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Web Application'
                sh 'ls -l'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Web Application'
                sh 'test -f index.html'
                sh "grep -q 'Welcome to My DevOps Project' index.html"
            }
        }

        stage('Package') {
            steps {
                echo 'Preparing application package'
                sh 'tar -czf website.tar.gz index.html'
                sh 'ls -lh website.tar.gz'
            }
        }

        stage('Complete') {
            steps {
                echo 'Jenkins CI Pipeline Completed Successfully!'
            }
        }
    }
}
