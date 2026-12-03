
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code downloaded successfully!'
            }
        }

        stage('Validate Project') {
            steps {
                sh 'test -f Dockerfile'
                sh 'test -f websites/index.html'
                echo 'Project validation successful!'
            }
        }

        stage('Deploy to AWS EC2') {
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
                        -o ConnectTimeout=15 \
                        "$SSH_USER@13.239.83.188" <<'REMOTE'

                        set -e

                        echo "Preparing EC2 server..."

                        if ! command -v git >/dev/null 2>&1; then
                            sudo dnf install -y git
                        fi

                        APP_DIR=/home/ec2-user/devops-revision-deploy

                        mkdir -p "$APP_DIR"

                        if [ -d "$APP_DIR/.git" ]; then
                            git -C "$APP_DIR" pull origin master
                        else
                            git clone \
                            https://github.com/ajayheisenberg/devops-revision.git \
                            "$APP_DIR"
                        fi

                        cd "$APP_DIR"

                        echo "Building Docker image..."

                        sudo docker build \
                        -t devops-revision-app:latest .

                        echo "Removing old application container..."

                        sudo docker rm -f devops-revision-app || true

                        echo "Starting new application container..."

                        sudo docker run -d \
                        --restart unless-stopped \
                        --name devops-revision-app \
                        -p 80:80 \
                        devops-revision-app:latest

                        echo "Checking running containers..."

                        sudo docker ps

                        echo "Testing application..."

                        curl -fsS http://localhost/ > /dev/null

                        echo "APPLICATION DEPLOYED SUCCESSFULLY!"

REMOTE
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'AWS EC2 DEPLOYMENT SUCCESSFUL!'
        }

        failure {
            echo 'AWS EC2 DEPLOYMENT FAILED!'
        }
    }
}

    
