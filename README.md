pipeline {
    agent any

    environment {
        VM_USER     = 'ubuntu'
        VM_IP       = '172.31.40.133'
        APP_DIR     = '/home/ubuntu/deployed-app'
        SSH_CRED_ID = 'vm-ssh-key'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com' + '/SaiNeha14/jenkins-vm-deploy.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'ls -la'
            }
        }

        stage('Deploy to VM') {
            steps {
                echo 'Deploying files to VM...'
                sshagent(credentials: ["${SSH_CRED_ID}"]) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${VM_USER}@${VM_IP} 'mkdir -p ${APP_DIR}'
                        scp -o StrictHostKeyChecking=no -r * ${VM_USER}@${VM_IP}:${APP_DIR}/
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment to VM succeeded!'
        }
        failure {
            echo 'Deployment failed. Check Console Output.'
        }
    }
}
