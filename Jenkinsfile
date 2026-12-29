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
        EKS_CLUSTER_NAME = 'jenkins-eks-cluster'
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
        stage('Verify EKS Connection') {
    steps {
        sh '''
            echo "Updating kubeconfig..."

            aws eks update-kubeconfig \
                --region eu-north-1 \
                --name jenkins-eks-cluster

            echo "Checking EKS nodes..."

            kubectl get nodes

            echo "Checking Kubernetes namespace..."

            kubectl get pods -n default
        '''
    }
}

        stage('Deploy to EKS') {
            steps {
                sh '''
                    echo "Updating EKS kubeconfig..."

                    aws eks update-kubeconfig \
                        --region ${AWS_REGION} \
                        --name ${EKS_CLUSTER_NAME}

                    echo "Checking Kubernetes connection..."

                    kubectl get nodes

                    echo "Applying Kubernetes deployment..."

                    kubectl apply -f deploymentservice.yaml

                    echo "Waiting for Spring Boot deployment..."

                    kubectl rollout status deployment/spring-boot-k8s-deployment \
                        --timeout=180s

                    echo "Checking application pods..."

                    kubectl get pods

                    echo "Checking Kubernetes services..."

                    kubectl get services
                '''
            }
        }
    }

    post {
        success {
            echo 'Spring Boot application successfully deployed to Amazon EKS!'
        }

        failure {
            echo 'Pipeline failed. Please check the Jenkins console output.'
        }
    }
}
