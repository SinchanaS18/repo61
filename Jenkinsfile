
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'sinchanas2026/exp5'
    }

    stages {

        stage('Build Application') {
            steps {
                echo 'Building the application...'
                bat 'dir'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %DOCKER_IMAGE%:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub_credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {{
    powershell '''
        Write-Host "Docker username: $env:DOCKER_USER"
        Write-Host "Password received: $([bool]$env:DOCKER_PASS)"
        Write-Host "Password length: $($env:DOCKER_PASS.Length)"
    '''

   
                    powershell '''
                        $env:DOCKER_PASS | docker login --username $env:DOCKER_USER --password-stdin
                        if ($LASTEXITCODE -ne 0) {
                            exit 1
                        }
                    '''

                    bat 'docker push %DOCKER_IMAGE%:latest'

                    powershell 'docker logout'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
