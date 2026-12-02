
pipeline {
    agent any

    stages {

        stage('Connect to AWS EC2') {
            steps {
                echo 'Connecting to AWS EC2...'

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                        -o StrictHostKeyChecking=accept-new \
                        -o ConnectTimeout=15 \
                        "$SSH_USER@3.25.136.51" \
                        "hostname"
                    '''
                }
            }
        }

        stage('Check Remote Docker') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                        -o StrictHostKeyChecking=accept-new \
                        "$SSH_USER@3.25.136.51" \
                        "sudo docker --version && sudo docker ps"
                    '''
                }
            }
        }

        stage('Run Remote Docker Test') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                        -o StrictHostKeyChecking=accept-new \
                        "$SSH_USER@3.25.136.51" \
                        "sudo docker run --rm hello-world"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'JENKINS SUCCESSFULLY CONNECTED TO AWS EC2!'
        }

        failure {
            echo 'EC2 CONNECTION OR REMOTE DOCKER TEST FAILED!'
        }
    }
}

