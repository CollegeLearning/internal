
pipeline {
    agent any

    stages {
        stage('1. Check Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Build') {
            steps {
                bat 'python -m py_compile app.py'
            }
        }

        stage('3. Test') {
            steps {
                bat 'echo Testing'
            }
        }

        stage('4. Run') {
            steps {
                bat 'python app.py'
            }
        }
    }

    post {
        success {
            echo 'Successful'
        }

        failure {
            echo 'Unsuccessful'
        }
    }
}
