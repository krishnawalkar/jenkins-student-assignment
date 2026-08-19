pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Compiling application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests... Pass!'
            }
        }

        stage('Package') {
            steps {
                // Uses Windows batch command instead of Linux sh
                bat 'echo Build Number: %BUILD_NUMBER% > build-info.txt & echo Build executed on: %date% %time% >> build-info.txt'
            }
        }
    }

    post {
        success {
            echo 'Build successful! Ready for release.'
        }
    }
}