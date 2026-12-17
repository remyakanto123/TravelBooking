pipeline {
    agent any

    environment {
        // ===== CHANGE THESE =====
        DOCKERHUB_USER = 'remya01'
        FRONTEND_REPO  = 'travelbooking-frontend'
        BACKEND_REPO   = 'travelbooking-backend'
        FRONTEND_DIR   = 'client'   // folder with the front end Dockerfile
        BACKEND_DIR    = 'server'    // folder with the back end Dockerfile
        // ========================

        IMAGE_TAG        = "${BUILD_NUMBER}"
        FRONTEND_IMAGE   = "${DOCKERHUB_USER}/${FRONTEND_REPO}"
        BACKEND_IMAGE    = "${DOCKERHUB_USER}/${BACKEND_REPO}"
        DB_PASSWORD      = credentials('mysql-app-password')
        DB_ROOT_PASSWORD = credentials('mysql-root-password')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Images') {
            steps {
                sh 'docker build -t $FRONTEND_IMAGE:$IMAGE_TAG -t $FRONTEND_IMAGE:latest ./$FRONTEND_DIR'
                sh 'docker build -t $BACKEND_IMAGE:$IMAGE_TAG -t $BACKEND_IMAGE:latest ./$BACKEND_DIR'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push $FRONTEND_IMAGE:$IMAGE_TAG
                        docker push $FRONTEND_IMAGE:latest
                        docker push $BACKEND_IMAGE:$IMAGE_TAG
                        docker push $BACKEND_IMAGE:latest
                    '''
                }
            }
        }

	stage('Deploy') {
    	    steps {
                withCredentials([
                    string(credentialsId: 'db-name', variable: 'DB_NAME'),
                    string(credentialsId: 'session-secret', variable: 'SESSION_SECRET')
                ]) {
                   sh 'docker compose up -d --wait'
                   sh 'docker compose up -d --force-recreate --no-deps frontend'
                }
            }
       }
        
       stage('Verify') {
            steps {
                sh 'curl -fsS --retry 12 --retry-delay 5 --retry-all-errors http://localhost/ > /dev/null'
                sh 'docker compose ps'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        failure {
            sh 'docker compose logs --tail=50 || true'
        }
    }
}
