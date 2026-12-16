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

    stage('Install') {
      agent { docker { image 'node:22-alpine'; args '-e HOME=/tmp'; reuseNode true } }
      steps {
        sh 'npm ci'
      }
    }

    stage('Lint et Tests en parallèle') {
      parallel {
        stage('Lint') {
          agent { docker { image 'node:22-alpine'; args '-e HOME=/tmp'; reuseNode true } }
          steps {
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
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
      }
    }

    stage('Scan sécurité') {
      steps {
        sh '''
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v trivy-cache:/root/.cache/ \
            aquasec/trivy:latest image \
            --exit-code 1 --severity CRITICAL --no-progress \
            ${IMAGE_NAME}:${IMAGE_TAG}
        '''
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'DH_USER',
                                          passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin ${REGISTRY}
            docker push ${IMAGE_NAME}:${IMAGE_TAG}
            docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest
            docker push ${IMAGE_NAME}:latest
          '''
        }
      }
    }

    stage('Déploiement recette') {
      when { branch 'main' }
      steps {
        sh '''
          docker rm -f demo-api-recette || true
          docker run -d --name demo-api-recette -p 3001:3000 \
            -e APP_VERSION=${IMAGE_TAG} ${IMAGE_NAME}:${IMAGE_TAG}
        '''
      }
    }

    stage('Smoke test') {
      when { branch 'main' }
      steps {
        sh '''
          for i in 1 2 3 4 5; do
            if docker exec demo-api-recette wget -qO- http://127.0.0.1:3000/health | grep -q ok; then
              echo "Smoke test OK"
              exit 0
            fi
            echo "Essai $i/5 : service pas prêt, nouvelle tentative dans 3 s"
            sleep 3
          done
          echo "Smoke test KO"
          exit 1
        '''
      }
    }

    stage('Validation production') {
      when { branch 'main' }
      steps {
        timeout(time: 10, unit: 'MINUTES') {
          input message: 'Déployer en production ?', ok: 'Déployer'
        }
        echo "Déploiement en production simulé : ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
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
