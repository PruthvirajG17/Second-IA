
pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK25'
    }

    environment {
        DOCKER_BIN = 'C:\\Program Files\\Docker\\Docker\\resources\\bin'
        DOCKER_IMAGE = 'pruthvirajg17/second-ia'
        SONAR_PROJECT_KEY = 'Second-IA'
        SONAR_PROJECT_NAME = 'Second-IA'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Tool Versions') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
                bat '"%DOCKER_BIN%\\docker.exe" --version'
            }
        }

        stage('Maven Clean & Build') {
            steps {
                bat 'mvn -B clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat '''
                        mvn -B sonar:sonar ^
                        -Dsonar.projectKey=%SONAR_PROJECT_KEY% ^
                        -Dsonar.projectName=%SONAR_PROJECT_NAME%
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def qg = waitForQualityGate(
                            abortPipeline: true
                        )

                        echo "Quality Gate Status: ${qg.status}"
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                bat '''
                    "%DOCKER_BIN%\\docker.exe" build ^
                    -t %DOCKER_IMAGE%:%BUILD_NUMBER% ^
                    -t %DOCKER_IMAGE%:latest .
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                        echo %DOCKER_PASS% | "%DOCKER_BIN%\\docker.exe" login -u %DOCKER_USER% --password-stdin
                        if errorlevel 1 exit /b 1

                        "%DOCKER_BIN%\\docker.exe" push %DOCKER_IMAGE%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1

                        "%DOCKER_BIN%\\docker.exe" push %DOCKER_IMAGE%:latest
                    '''
                }
            }
        }
    }

    post {
        always {
            bat '''
                "%DOCKER_BIN%\\docker.exe" logout || exit /b 0
            '''
            echo 'Pipeline execution finished.'
        }

        success {
            echo 'Build, SonarQube and Docker deployment completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
