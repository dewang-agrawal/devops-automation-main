
pipeline {
    agent any

    tools {
        maven 'maven_3_5_0'
    }

    environment {
        AWS_ACCOUNT_ID = '160071257600'
        AWS_REGION = 'eu-north-1'
        ECR_REPOSITORY = 'cicd-pipleline'
        ECR_REGISTRY = '160071257600.dkr.ecr.eu-north-1.amazonaws.com'
        IMAGE_TAG = 'latest'
    }

    stages {

        stage('Build Maven') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-integration:${IMAGE_TAG} .'
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    echo "Logging in to Amazon ECR..."

                    aws ecr get-login-password --region ${AWS_REGION} |
                    docker login --username AWS --password-stdin ${ECR_REGISTRY}

                    echo "Tagging Docker image..."

                    docker tag devops-integration:${IMAGE_TAG} \
                    ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}

                    echo "Pushing Docker image to ECR..."

                    docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}
                '''
            }
        }

        stage('Deploy to k8s') {
            steps {
                script {
                    kubernetesDeploy(
                        configs: 'deploymentservice.yaml',
                        kubeconfigId: 'k8sconfigpwd'
                    )
                }
            }
        }
    }
}
