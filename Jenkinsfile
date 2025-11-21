pipeline {
    agent any

    environment {
        IMAGE_NAME = "webapp"
        CONTAINER_NAME = "webapp_container"
        PORT = "8080"
    }

    stages {
        stage('Clone') {
            steps {
                echo "Clonage du dépôt..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Construction de l'image..."
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('Deploy') {
            steps {
                echo "Déploiement du container..."

                sh """
                    if [ \$(docker ps -aq -f name=${CONTAINER_NAME}) ]; then
                        docker rm -f ${CONTAINER_NAME} || true
                    fi

                    docker run -d --name ${CONTAINER_NAME} -p ${PORT}:80 ${IMAGE_NAME}:${BUILD_NUMBER}
                """
            }
        }
    }

    post {
        success { echo "Pipeline OK" }
        failure { echo "Pipeline échouée" }
    }
}
