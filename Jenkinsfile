
pipeline {
    agent any

    environment {
        APP_NAME = 'Greencart'

        AWS_REGION = 'ap-southeast-2'
        ECR_REGISTRY = '818360848045.dkr.ecr.ap-southeast-2.amazonaws.com'

        BACKEND_REPOSITORY = 'greencart-backend'
        FRONTEND_REPOSITORY = 'greencart-frontend'

        IMAGE_TAG = "build-${BUILD_NUMBER}"
    }

    stages {

        stage('Welcome') {
            steps {
                echo "Starting ${APP_NAME} CI/CD Pipeline"
            }
        }

        stage('Build Backend Image') {
            steps {
                sh '''
                    docker build \
                        -t greencart-backend:${BUILD_NUMBER} \
                        -f backend/Dockerfile \
                        backend
                '''
            }
        }

        stage('Build Frontend Image') {
            steps {
                sh '''
                    docker build \
                        --build-arg VITE_BACKEND_URL= \
                        --build-arg VITE_CURRENCY=Rs \
                        -t greencart-frontend:${BUILD_NUMBER} \
                        -f frontend/Dockerfile \
                        frontend
                '''
            }
        }

        stage('Test Greencart Images') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'greencart-backend-env',
                        variable: 'BACKEND_ENV_FILE'
                    )
                ]) {
                    sh '''
                        set -eu

                        TEST_NETWORK="greencart-ci-${BUILD_NUMBER}"
                        BACKEND_CONTAINER="greencart-backend-ci-${BUILD_NUMBER}"
                        FRONTEND_CONTAINER="greencart-frontend-ci-${BUILD_NUMBER}"

                        cleanup() {
                            docker rm -f "$FRONTEND_CONTAINER" >/dev/null 2>&1 || true
                            docker rm -f "$BACKEND_CONTAINER" >/dev/null 2>&1 || true
                            docker network rm "$TEST_NETWORK" >/dev/null 2>&1 || true
                        }

                        trap cleanup EXIT

                        echo "Creating isolated CI test network..."
                        docker network create "$TEST_NETWORK" >/dev/null

                        echo "Starting backend..."

                        docker run -d \
                            --name "$BACKEND_CONTAINER" \
                            --network "$TEST_NETWORK" \
                            --network-alias backend \
                            --env-file "$BACKEND_ENV_FILE" \
                            "greencart-backend:${BUILD_NUMBER}"

                        echo "Checking backend health..."

                        docker run --rm \
                            --network "$TEST_NETWORK" \
                            curlimages/curl:8.12.1 \
                            -fsS \
                            --retry 15 \
                            --retry-connrefused \
                            --retry-delay 2 \
                            --retry-max-time 35 \
                            http://backend:4000/health

                        echo "Starting frontend..."

                        docker run -d \
                            --name "$FRONTEND_CONTAINER" \
                            --network "$TEST_NETWORK" \
                            "greencart-frontend:${BUILD_NUMBER}"

                        echo "Checking frontend..."

                        docker run --rm \
                            --network "$TEST_NETWORK" \
                            curlimages/curl:8.12.1 \
                            -fsS \
                            --retry 10 \
                            --retry-connrefused \
                            --retry-delay 1 \
                            --retry-max-time 20 \
                            "http://${FRONTEND_CONTAINER}:80/" \
                            >/dev/null

                        echo "Backend and frontend tests passed."
                    '''
                }
            }
        }

        stage('Login to AWS ECR') {
            steps {
                sh '''
                    set -e

                    aws sts get-caller-identity

                    aws ecr get-login-password \
                        --region "$AWS_REGION" |
                    docker login \
                        --username AWS \
                        --password-stdin "$ECR_REGISTRY"
                '''
            }
        }

        stage('Push Backend Image') {
            steps {
                sh '''
                    set -e

                    docker tag \
                        "greencart-backend:${BUILD_NUMBER}" \
                        "${ECR_REGISTRY}/${BACKEND_REPOSITORY}:${IMAGE_TAG}"

                    docker push \
                        "${ECR_REGISTRY}/${BACKEND_REPOSITORY}:${IMAGE_TAG}"
                '''
            }
        }

        stage('Push Frontend Image') {
            steps {
                sh '''
                    set -e

                    docker tag \
                        "greencart-frontend:${BUILD_NUMBER}" \
                        "${ECR_REGISTRY}/${FRONTEND_REPOSITORY}:${IMAGE_TAG}"

                    docker push \
                        "${ECR_REGISTRY}/${FRONTEND_REPOSITORY}:${IMAGE_TAG}"
                '''
            }
        }
    }

    post {
        success {
            echo 'Both Greencart images built, tested and pushed to ECR!'
        }

        failure {
            echo 'Greencart pipeline failed. Check Console Output.'
        }

        always {
            sh 'docker logout "$ECR_REGISTRY" || true'
            echo 'Greencart CI/CD Pipeline execution finished.'
        }
    }
}
