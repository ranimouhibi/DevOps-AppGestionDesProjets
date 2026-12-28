
pipeline {
    agent any

    environment {
        BACKEND_IMAGE = 'ranimouhibi/gestion-projets-backend'
        FRONTEND_IMAGE = 'ranimouhibi/gestion-projets-frontend'
        DOCKER_TAG = '1.0'
        DEPLOY_DIR = '/opt/gestion-deploy'
        COMPOSE_PROJECT = 'devops-appgestiondesprojets'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ranimouhibi/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh '''
                            ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                                -Dsonar.projectKey=DevOps-AppGestionDesProjets \
                                -Dsonar.projectName=DevOps-AppGestionDesProjets
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'docker build -t ${FRONTEND_IMAGE}:${DOCKER_TAG} ./frontend'
            }
        }

        stage('Build Backend Docker Image') {
            steps {
                sh 'docker build -t ${BACKEND_IMAGE}:${DOCKER_TAG} ./backend'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USER" --password-stdin

                        docker push ${BACKEND_IMAGE}:${DOCKER_TAG}
                        docker push ${FRONTEND_IMAGE}:${DOCKER_TAG}

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker compose \
                        -p ${COMPOSE_PROJECT} \
                        -f ${DEPLOY_DIR}/docker-compose.yml \
                        pull backend frontend

                    docker compose \
                        -p ${COMPOSE_PROJECT} \
                        -f ${DEPLOY_DIR}/docker-compose.yml \
                        up -d --no-deps backend frontend
                '''
            }
        }
    }
}

