pipeline {
    agent any
    environment {
        DOCKER_IMAGE = "your-dockerhub-username/simple-node-app:${env.BUILD_NUMBER}"
        REGISTRY_CREDS = 'docker-hub-credentials-id'
    }
    stages {
        stage('Clone') {
            steps {
                checkout scm
            }
        }
        stage('Build & Push to Hub') {
            steps {
                script {
                    docker.withRegistry('https://docker.io', "${REGISTRY_CREDS}") {
                        def appImg = docker.build("${DOCKER_IMAGE}")
                        appImg.push()
                    }
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig(credentialsId: 'k8s-kubeconfig') {
                    sh "sed -i 's|IMAGE_PLACEHOLDER|${DOCKER_IMAGE}|g' k8s/deployment.yaml"
                    sh "kubectl apply -f k8s/deployment.yaml"
                }
            }
        }
    }
}