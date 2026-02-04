pipeline {
    agent any

    environment {
        ANSIBLE_INVENTORY = 'inventory'
    }

    stages {
        stage('Install Puppet Agent') {
            steps {
                sh '''
                echo "Installing Puppet Agent on Slave..."
                ssh ubuntu@192.168.56.11 "sudo apt-get update && sudo apt-get install -y puppet-agent"
                '''
            }
        }

        stage('Install Docker via Ansible') {
            steps {
                sh '''
                ansible-playbook -i ${ANSIBLE_INVENTORY} install_docker.yml
                '''
            }
        }

        stage('Build and Deploy PHP Docker Container') {
            steps {
                git branch: 'master', url: 'https://github.com/<your-username>/phpapp.git'
                sh '''
                ssh ubuntu@192.168.56.11 "docker rm -f phpapp || true"
                ssh ubuntu@192.168.56.11 "cd /home/ubuntu && git clone https://github.com/<your-username>/phpapp.git || cd phpapp && git pull"
                ssh ubuntu@192.168.56.11 "cd /home/ubuntu/phpapp && docker build -t phpapp:latest ."
                ssh ubuntu@192.168.56.11 "docker run -d -p 80:80 --name phpapp phpapp:latest"
                '''
            }
        }
    }

    post {
        failure {
            sh '''
            echo "Build failed! Cleaning up..."
            ssh ubuntu@192.168.56.11 "docker rm -f phpapp || true"
            '''
        }
    }
}
