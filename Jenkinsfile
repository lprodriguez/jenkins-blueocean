pipeline {
  agent any
  stages {
    stage('Compile') {
      steps {
        echo 'Estoy compilando'
        sh 'date'
      }
    }

    stage('Testing') {
      steps {
        echo 'Estoy en testing'
      }
    }

    stage('Deploy') {
      steps {
        echo 'Estoy en testing'
      }
    }

  }
  environment {
    AUTHOR = 'Juan'
  }
}