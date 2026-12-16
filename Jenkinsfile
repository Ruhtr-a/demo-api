pipeline {
  agent any

  environment {
    REGISTRY   = 'docker.io'
    IMAGE_NAME = 'arthurx2/demo-api-cicd'
  }

  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
    skipDefaultCheckout(true)
  }

  stages {
    stage('Checkout') {
      steps {
        script {
          def scmVars = checkout scm
          env.GIT_COMMIT_SHORT = scmVars.GIT_COMMIT.take(7)
          env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
          echo "Image : ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
        }
      }
    }

    stage('Install & Lint') {
      agent { docker { image 'node:22-alpine'; args '-e HOME=/tmp'; reuseNode true } }
      steps {
        sh 'npm ci'
        sh 'npm run lint'
      }
    }

    stage('Tests') {
      agent { docker { image 'node:22-alpine'; args '-e HOME=/tmp'; reuseNode true } }
      environment {
        JEST_JUNIT_OUTPUT_DIR  = 'reports'
        JEST_JUNIT_OUTPUT_NAME = 'junit.xml'
      }
      steps {
        sh 'npm test -- --reporters=default --reporters=jest-junit'
      }
      post {
        always { junit 'reports/junit.xml' }
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
      }
    }
  }

  post {
    always {
      sh 'docker logout ${REGISTRY} || true'
      cleanWs()
    }
    success { echo "Pipeline réussi : ${env.IMAGE_NAME}:${env.IMAGE_TAG}" }
    failure { echo "Pipeline en échec : voir les logs du build ${env.BUILD_NUMBER}" }
  }
}
