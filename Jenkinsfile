pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = 'sumeetgaurav'
        IMAGE_NAME = 'starbucks'
        IMAGE_TAG = 'v1.1.0'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/sumeetgaurav/starbucks-app-jenkins-docker.git'
            }
        }

        stage('Build Image') {
            steps {
                sh '''
                    docker build -t $DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Login and Push Image to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                     
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG

                        docker logout
                    '''
                }
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                    
                    docker rm -f starbucks-container || true
                    docker run -d \
                    --name starbucks-container \
                    -p 3000:3000 \
                    $DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }
    }
}