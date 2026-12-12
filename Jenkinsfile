 pipeline {
    agent any

    stages {
        stage('Check Python Version') {
            steps {
                script {
                    sh 'python3 --version'
                }
            }
        }

        stage('Run Python Script') {
            steps {
                script {
                    sh 'python3 helloworld.py'
                }
            }
        }
    }
}