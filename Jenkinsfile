
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        DOCKER_IMAGE = 'pruthvirajg17/second-ia-1'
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
                bat 'where docker'
                bat 'docker --version'
            }
        }

        stage('Docker Availability') {
            steps {
                bat 'docker info'
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn -B clean verify'
            }
        }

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

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                bat '''
                    docker build ^
                    -t %DOCKER_IMAGE%:%BUILD_NUMBER% ^
                    -t %DOCKER_IMAGE%:latest .
                '''
            }
        }

        
stage('Docker Hub Push') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-pat-new',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASSWORD'
        )]) {
            echo "Docker Hub username: ${DOCKER_USER}"
            echo "Docker password length: ${DOCKER_PASSWORD.length()}"
            powershell '''
                $psi = New-Object System.Diagnostics.ProcessStartInfo
                $psi.FileName = "docker"
                $psi.Arguments = "login --username $env:DOCKER_USER --password-stdin"
                $psi.RedirectStandardInput = $true
                $psi.UseShellExecute = $false

                $process = [System.Diagnostics.Process]::Start($psi)
                $process.StandardInput.WriteLine($env:DOCKER_PASSWORD)
                $process.StandardInput.Close()
                $process.WaitForExit()

                if ($process.ExitCode -ne 0) {
                    exit $process.ExitCode
                }

                docker push "$env:DOCKER_IMAGE`:$env:BUILD_NUMBER"
                if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                docker push "$env:DOCKER_IMAGE`:latest"
                if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                docker logout
            '''
        }
    }
}

    }

    post {
        always {
            bat 'docker logout || exit /b 0'
            echo 'Pipeline execution finished.'
        }

        success {
            echo 'SUCCESS: SonarQube analysis passed!'
            echo 'SUCCESS: Docker image pushed to Docker Hub!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check console output.'
        }
    }
}
