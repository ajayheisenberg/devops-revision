pipeline {
    agent any
   
    stages {
        stage('checkout') {
            steps {
                echo 'Source code checkout stage'
            }
        }   
        stage('validate project') {
            steps {
                sh 'test -f READMEmd'
                sh 'test -f website/index.html'
                echo 'Project files verified'
            }
        }
        stage('check Dockerfile') {
            steps {
                sh 'test -f Dockerfile'
                echo 'Dockerfile exists!'
            }
        }
        stage('Build stage') {
            steps {
                echo 'All validation stages completed successfully'
            }
        }
    }
    post {
        success {
            echo 'PIPELINE SUCCESS'
        }
        failure {
            echo 'PIPELINE FAILED'
        }
    }
}
