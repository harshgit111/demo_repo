pipeline {
    agent { label 'test-node' }

    stages {
        stage('Deploy to Test Node') {
            steps {
                sh '''
                mkdir -p /tmp/test-deployment
                cp -r . /tmp/test-deployment/
                '''
            }
        }
    }

    post {
        success {
            build job: 'Push-to-Prod'
        }
    }
}
