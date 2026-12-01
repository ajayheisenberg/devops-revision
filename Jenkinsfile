
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded successfully!'
            }
        }

        stage('Validate Project') {
            steps {
                sh 'test -f README.md'
                sh 'test -f websites/index.html'
                sh 'test -f Dockerfile'
                sh 'test -f docker-compose.yml'

                echo 'Project validation successful!'
            }
        }

        stage('Validate Docker Compose') {
            steps {
                sh 'docker compose config -q'

                echo 'Docker Compose configuration is valid!'
            }
        }

        stage('Build and Deploy') {
            steps {
                sh 'docker compose up -d --build'

                echo 'Application deployment completed!'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker compose ps'
                sh 'curl -fsS http://localhost:8086 > /dev/null'

                echo 'Website is responding successfully!'
            }
        }
    }

    post {
        success {
            echo 'CI/CD PIPELINE SUCCESS!'
        }

        failure {
            echo 'CI/CD PIPELINE FAILED!'
        }
    }
}

