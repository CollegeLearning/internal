pipeline{
    agent any
    environment{
        "REGISTRY"="localhost:5000"
        "IMAGE_NAME"="abc"
        "PYTHON"="C:\\Users\\LENOVO\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe"
    }
    stage{
        stage('1.Checkout code'){
            steps{
                checkout scm
            }
        }
        stage('2.Application Test'){
            steps{
                bat 'python -m py_compile app.py'
            }
        }
        stage('3.Docker tag and build'){
            steps{
                bat 'docker build -t ${"REGISTRY"}/${"IMAGE_NAME"}:${BUILD_NUMBER} -t ${"REGISTRY"}/${"IMAGE_NAME"}:latest'
            }
        }
        stage('4.Docker push'){
            steps{
                bat 'docker push -t ${"REGISTRY"}/${"IMAGE_NAME"}:${BUILD_NUMBER} -t ${"REGISTRY"}/${"IMAGE_NAME"}:latest'
                bat 'docker push -t ${"REGISTRY"}/${"IMAGE_NAME"}:latest'
            }
        }
    }
    post{
        success{
            echo"success"
        }
        failure{
            echo "fail"
        }
    }
}
