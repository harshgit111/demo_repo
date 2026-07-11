pipeline {
    agent any

    stages {
        stage('Pull Repository') {
            steps {
                sh 'mkdir -p workspace-output'
                sh 'cp -r * workspace-output/ || true'
            }
        }
    }
}
