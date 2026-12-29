
pipeline {
    agent any

    environment {
        VM_USER     = 'ubuntu'
        VM_IP       = '172.31.40.133'
        APP_DIR     = '/var/www/html'
        SSH_CRED_ID = 'vm-ssh-key'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy to VM') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: "${SSH_CRED_ID}", keyFileVariable: 'SSH_KEY')]) {
                    sh """
                        scp -i "\$SSH_KEY" -o StrictHostKeyChecking=no -r * ${VM_USER}@${VM_IP}:${APP_DIR}/
                    """
                }
            }
        }
    }
}
