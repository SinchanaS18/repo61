pipeline {
 agent any
 environment {
 DOCKER_IMAGE = 'sinchanas2026/exp5'
 DOCKER_CREDENTIALS = 'dockerhub_credentials'
 }
 stages {
 stage('Checkout') {
 steps {
 git branch: 'main',
 url: 'https://github.com/SinchanaS18/repo61/edit/main/Jenkinsfile'
 }
 }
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
 withCredentials([
 usernamePassword(
 credentialsId: 'dockerhub_credentials',
 usernameVariable: 'DOCKER_USER',
 passwordVariable: 'DOCKER_PASS'
 )
 ]) {
 bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'
 bat 'docker push %DOCKER_IMAGE%:latest'
 bat 'docker logout'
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
