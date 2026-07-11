pipeline {
    agent { label 'prod-node' }

    stages {
        stage('Deploy to Prod Server') {
            steps {
                sh '''
                mkdir -p /tmp/prod-deployment
                cp -r . /tmp/prod-deployment/
                '''
            }
        }
    }
}