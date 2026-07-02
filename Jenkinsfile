pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = "9817310291/simple-node-app:${env.BUILD_NUMBER}"
        REGISTRY_CREDS = 'docker-hub-credentials-id'
        
        // Define your 3 external public repository URLs
        APP_CODE_REPO = 'https://github.com/dpkdhiman1/code.git'
        DOCKERFILE_REPO = 'https://github.com/dpkdhiman1/docker.git'
        K8S_MANIFEST_REPO = 'https://github.com/dpkdhiman1/kubernetes.git'
    }
    
    stages {
        stage('Pull All Repositories') {
            steps {
                cleanWs() // Erases past artifacts so environments do not mix
                
                // 1. Pull down app.js into a folder named "app-src"
                dir('app-src') {
                    git branch: 'main', url: "${APP_CODE_REPO}"
                }
                
                // 2. Pull down the Dockerfile into a folder named "docker-env"
                dir('docker-env') {
                    git branch: 'main', url: "${DOCKERFILE_REPO}"
                }
                
                // 3. Pull down the deployment.yaml into a folder named "k8s-env"
                dir('k8s-env') {
                    git branch: 'main', url: "${K8S_MANIFEST_REPO}"
                }
            }
        }
        
                stage('Assemble and Build Image') {
            steps {
                script {
                    // Merges your codebase straight into the Dockerfile directory
                    sh "cp -r app-src/* docker-env/"
                    
                    // Navigate into the target build environment folder
                    dir('docker-env') {
                        // Use the credential binding block directly
                        withCredentials([usernamePassword(credentialsId: "${REGISTRY_CREDS}", passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                            // Native shell commands guarantee precise error outputs
                            sh "docker login -u ${DOCKER_USERNAME} -p ${DOCKER_PASSWORD}"
                            sh "docker build -t ${DOCKER_IMAGE} ."
                            sh "docker push ${DOCKER_IMAGE}"
                        }
                    }
                }
            }
        }

        
        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig(credentialsId: 'k8s-kubeconfig') {
                    // Modifies the manifest pulled inside the k8s-env sub-folder
                    sh "sed -i 's|IMAGE_PLACEHOLDER|${DOCKER_IMAGE}|g' k8s-env/deployment.yaml"
                    sh "kubectl apply -f k8s-env/deployment.yaml"
                }
            }
        }
    }
}