pipeline {
    agent any // Run on any available agent/node

    stages {
        stage('Hello') {
            steps {
                echo 'Hello from the Jenkinsfile!'
                sh 'ls -la' // 'sh' is a pipeline step to run a shell command
            }
        }
        stage('Goodbye') {
            steps {
                echo 'Pipeline finished. Goodbye!'
            }
        }
    }
}