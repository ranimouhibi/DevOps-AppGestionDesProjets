
pipeline {
    agent any

    environment {
        BACKEND_IMAGE = 'ranimouhibi/gestion-projets-backend'
        FRONTEND_IMAGE = 'ranimouhibi/gestion-projets-frontend'
        DOCKER_TAG = '1.0'
    }

    stages {

        // 1. Get source code from GitHub
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ranimouhibi/DevOps-AppGestionDesProjets.git'
            }
        }

        // 2. Build Spring Boot Backend
        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        // 3. Analyze code with SonarQube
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

        // 4. Wait for SonarQube Quality Gate
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // 5. Build Angular Frontend
        stage('Build Frontend') {
            steps {
                sh 'docker build -t ${FRONTEND_IMAGE}:${DOCKER_TAG} ./frontend'
            }
        }

        // 6. Build Backend Docker Image
        stage('Build Backend Docker Image') {
            steps {
                sh 'docker build -t ${BACKEND_IMAGE}:${DOCKER_TAG} ./backend'
            }
        }

        // 7. Push images to Docker Hub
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
    }
}

