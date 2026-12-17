pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven3'
    }

    environment {
        IMAGE_NAME = 'pruthvirajg17/second-ia'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn -B clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }


stage('Docker Hub Login and Push') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-credentials-1',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_TOKEN'
        )]) {
            bat '''
                @echo off
                powershell -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | docker login --username $env:DOCKER_USER --password-stdin"
                if errorlevel 1 exit /b 1

                docker push %IMAGE_NAME%:%IMAGE_TAG%
                if errorlevel 1 exit /b 1

                docker logout
            '''
        }
    }
}
    }

    post {
        success {
            echo 'Application built and Docker image pushed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
