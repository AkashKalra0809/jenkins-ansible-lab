pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading project from GitHub'
                checkout scm
            }
        }

        stage('Validate Ansible') {
            steps {
                echo 'Checking Ansible playbook syntax'

                sh '''
                    ansible-playbook \
                    -i localhost, \
                    -c local \
                    ansible/nginx.playbook.yml \
                    --syntax-check
                '''
            }
        }
    }
}
