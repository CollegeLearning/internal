pipeline{
  agent any{
    stages{
      stage('1.check code'){
        steps{
          checkout scm
        }
      }
      stage('2.build'){
        steps{
          bat 'pythom -m py_compile app.py'
        }
      }
      stage('3.Test'){
        steps{
        bat 'echo"Testing"'
        }
      }
      stage('4.Run'){
        steps{
          bat 'python app.py'
        }
      }
    }
    post{
      success{
        echo 'Successful'
      }
      failure{
        echo'unsuccessful'
      }
    }
  }
}
