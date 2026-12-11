pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
  }

  environment {
    AWS_REGION = 'ap-south-1'
    ECR_REPOSITORY = 'demo-app'
    AWS_ACCOUNT_ID = credentials('aws-account-id')
    IMAGE_TAG = "${GIT_COMMIT.take(7)}"
    GITOPS_REPO = 'https://github.com/<YOUR_GITHUB_USERNAME>/aws-devsecops-gitops.git'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Unit Tests') {
      steps {
        sh '''
          python3 -m pip install -r app/requirements.txt pytest
          python3 -m pytest -q --junitxml=test-results.xml
        '''
      }
      post {
        always {
          junit 'test-results.xml'
        }
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonarqube-server') {
          sh 'sonar-scanner'
        }
      }
    }

    stage('Build Image') {
      steps {
        sh '''
          docker build \
            --label org.opencontainers.image.revision=$GIT_COMMIT \
            -t $ECR_REPOSITORY:$IMAGE_TAG .
        '''
      }
    }

    stage('Trivy Scan') {
      steps {
        sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL $ECR_REPOSITORY:$IMAGE_TAG'
      }
    }

    stage('Push to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION \
            | docker login --username AWS --password-stdin \
              $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

          docker tag $ECR_REPOSITORY:$IMAGE_TAG \
            $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG

          docker push \
            $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG
        '''
      }
    }

    stage('Update GitOps Repository') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'gitops-repo-credentials',
          usernameVariable: 'GIT_USER',
          passwordVariable: 'GIT_TOKEN'
        )]) {
          sh '''
            rm -rf gitops-work
            git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/<YOUR_GITHUB_USERNAME>/aws-devsecops-gitops.git gitops-work
            cd gitops-work
            sed -i "s|image: .*|image: $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG|" apps/demo-app/deployment.yaml
            git config user.email "jenkins@example.invalid"
            git config user.name "Jenkins CI"
            git add apps/demo-app/deployment.yaml
            git commit -m "deploy: update demo-app to $IMAGE_TAG"
            git push origin main
          '''
        }
      }
    }
  }

  post {
    always {
      cleanWs()
    }
  }
}
