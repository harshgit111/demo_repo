pipeline {
    agent { label 'test-node' }

    stages {
        stage('Deploy to Test Server') {
            steps {
                sh '''
                mkdir -p /tmp/test-deployment
                cp -r . /tmp/test-deployment/
                '''
            }
        }
    }
}