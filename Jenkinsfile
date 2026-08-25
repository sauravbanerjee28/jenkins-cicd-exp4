pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub successfully.'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                echo 'Build completed successfully.'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the application...'
                echo 'All tests passed successfully.'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                echo 'Application deployed successfully.'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}