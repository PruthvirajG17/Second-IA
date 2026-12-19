
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        DOCKER_BIN = 'C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe'

        DOCKER_IMAGE = 'pruthvirajg17/second-ia-1'

        SONAR_PROJECT_KEY = 'Second-IA'
        SONAR_PROJECT_NAME = 'Second-IA'

        DOCKER_CREDS = credentials('dockerhub-creds')
    }

    stages {

        // 1. Checkout source code
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Verify installed tools
        stage('Tool Versions') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
                bat '"%DOCKER_BIN%" --version'
            }
        }

        // 3. Maven build
        stage('Maven Build') {
            steps {
                bat 'mvn -B clean verify'
            }
        }

        // 4. SonarQube analysis
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat '''
                        mvn -B sonar:sonar ^
                        -Dsonar.projectKey=%SONAR_PROJECT_KEY% ^
                        -Dsonar.projectName=%SONAR_PROJECT_NAME%
                    '''
                }
            }
        }

        // 5. SonarQube quality gate
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // 6. Build Docker image
        stage('Docker Build') {
            steps {
                bat '''
                    "%DOCKER_BIN%" build ^
                    -t %DOCKER_IMAGE%:%BUILD_NUMBER% ^
                    -t %DOCKER_IMAGE%:latest .
                '''
            }
        }

        // 7. Login and push to Docker Hub
        stage('Docker Hub Push') {
            steps {

                bat '''
                    echo %DOCKER_CREDS_PSW% | "%DOCKER_BIN%" login ^
                    -u "%DOCKER_CREDS_USR%" ^
                    --password-stdin
                '''

                bat '"%DOCKER_BIN%" push %DOCKER_IMAGE%:%BUILD_NUMBER%'

                bat '"%DOCKER_BIN%" push %DOCKER_IMAGE%:latest'
            }
        }
    }

    post {
        always {
            bat '''
                "%DOCKER_BIN%" logout
            '''
            echo 'Pipeline execution finished.'
        }

        success {
            echo 'SUCCESS: SonarQube analysis and Docker Hub push completed!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check Jenkins console output.'
        }
    }
}
