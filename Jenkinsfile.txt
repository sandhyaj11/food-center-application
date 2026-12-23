pipeline {
    agent any

    tools {
        nodejs 'node-js'
    }

    environment {
        DOCKER_USER = 'sandhya811'
        IMAGE_NAME = 'food-center-application'
        IMAGE_TAG = "${BUILD_NUMBER}"
        SONAR_PROJECT_KEY = 'food-center-application'
    }

    stages {

        stage('1. Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('2. Checkout Code') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/sandhyaj11/food-center-application.git'
            }
        }

        stage('3. SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                            -Dsonar.projectName=Food-Center-Application \
                            -Dsonar.sources=src \
                            -Dsonar.exclusions=**/node_modules/**,**/build/**
                        """
                    }
                }
            }
        }

        stage('4. Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('5. OWASP Dependency Check') {
            steps {
                dependencyCheck(
                    odcInstallation: 'dp-check',
                    additionalArguments: '--scan ./ --format XML --format HTML'
                )

                dependencyCheckPublisher(
                    pattern: '**/dependency-check-report.xml'
                )
            }
        }

        stage('6. Docker Image Build') {
            steps {
                script {
                    docker.build(
                        "${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                    )
                }
            }
        }

        stage('7. Trivy Filesystem Scan') {
            steps {
                sh 'trivy fs .'
            }
        }

        stage('8. Trivy Docker Image Scan') {
            steps {
                sh """
                    trivy image ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

        stage('9. Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        'dockerhub'
                    ) {
                        docker.image(
                            "${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                        ).push()

                        docker.image(
                            "${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                        ).push('latest')
                    }
                }
            }
        }

        stage('10. Deploy Container') {
            steps {
                sh """
                    docker rm -f food-center-app || true

                    docker run -d \
                    --name food-center-app \
                    -p 3000:3000 \
                    ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }
    }

    post {
        always {
            echo 'DevSecOps Pipeline Execution Finished'
        }

        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
