pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Portfolio'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Portfolio'
            }
        }
    }
}