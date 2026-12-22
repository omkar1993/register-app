pipeline {
    agent {
        label 'Jenkins-Agent'
    }

    tools {
        jdk 'Java21'
        maven 'Maven3'
    }

    environment {
        APP_NAME    = 'register-app-pipeline'
        RELEASE     = '1.0.0'
        DOCKER_USER = 'omkar1993'
        IMAGE_NAME  = "${DOCKER_USER}/${APP_NAME}"
        IMAGE_TAG   = "${RELEASE}-${BUILD_NUMBER}"
        JENKINS_API_TOKEN = credentials("JENKINS_API_TOKEN")
    }

    stages {

        stage('Cleanup Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout from SCM') {
            steps {
                git branch: 'main',
                    credentialsId: 'github',
                    url: 'https://github.com/omkar1993/register-app.git'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Test Application') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv(
                    installationName: 'sonarqube-server',
                    credentialsId: 'jenkins-sonarqube-token'
                ) {
                    sh '''
                        mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar
                    '''
                }
            }
        }

        /*
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qg = waitForQualityGate(
                            abortPipeline: false,
                            credentialsId: 'jenkins-sonarqube-token'
                        )

                        echo "Quality Gate Status: ${qg.status}"
                    }
                }
            }
        }
        */

        stage('Build & Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        'dockerhub'
                    ) {
                        def dockerImage = docker.build(
                            "${IMAGE_NAME}:${IMAGE_TAG}"
                        )

                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }

        stage('Trivy Scan') {
            steps {
                script {
                    sh """
                        docker run --rm \
                            -v /var/run/docker.sock:/var/run/docker.sock \
                            aquasec/trivy:latest \
                            image \
                            ${IMAGE_NAME}:latest \
                            --no-progress \
                            --scanners vuln \
                            --exit-code 0 \
                            --severity HIGH,CRITICAL \
                            --format table
                    """
                }
            }
        }

        stage('Cleanup Artifacts') {
            steps {
                script {
                    sh """
                        docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || true
                        docker rmi ${IMAGE_NAME}:latest || true
                    """
                }
            }
        }

        stage('Trigger CD Pipeline') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'jenkins-cd-credentials',
                        usernameVariable: 'CD_USER',
                        passwordVariable: 'JENKINS_API_TOKEN'
                    )
                ]) {
                    sh '''
                        curl --fail --show-error --silent \
                            --user "$CD_USER:$JENKINS_API_TOKEN" \
                            --request POST \
                            --header 'Content-Type: application/x-www-form-urlencoded' \
                            --data-urlencode "IMAGE_TAG=$IMAGE_TAG" \
                            'http://ec2-3-27-40-74.ap-southeast-2.compute.amazonaws.com:8080/job/gitops-register-app-cd/buildWithParameters?token=gitops-token'
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check the console output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
