pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="abh-app"
  }
    stages{
      stage("1.check source code"){
        steps{
          checkout scm
        }
      }
      stage("2.application build test"){
        steps{
          bat '"C:\\Users\\VARSHA V\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
        }
      }
      stage("3.build and tag image"){
        steps{
          bat'"C:\\Users\\VARSHA V\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
        }
      }
      stage("4.push"){
        steps{
          bat'"C:\\Users\\VARSHA V\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
        }
      }
    }
    post{
      success{
        echo 'pipeline succeeded'
      }
    }
  }
