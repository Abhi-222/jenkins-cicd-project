pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code Checkout Stage'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh 'ansible-playbook -i inventory/staging deploy.yml'
            }
        }

        stage('Approval') {
            steps {
                input message: 'Deploy to Production?'
            }
        }

        stage('Deploy to Production') {
            steps {
                sh 'ansible-playbook -i inventory/production deploy.yml'
            }
        }
    }
}
