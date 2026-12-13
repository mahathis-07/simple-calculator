pipeline {
    agent any
    environment {
    PATH = "/Applications/Docker.app/Contents/Resources/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
}
    tools {
        jdk 'jdk25'
        maven 'maven3'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Docker Check') {
            steps { sh 'docker version' }
        }
        stage('Build') {
            steps { sh 'mvn clean compile' }
        }
        stage('Unit Tests') {
            steps { sh 'mvn test' }
        }
        stage('Package') {
            steps { sh 'mvn package -DskipTests' }
        }
        stage('Docker Build') {
            steps { sh 'docker build -t simple-calculator:%BUILD_NUMBER% -t simple-calculator:latest .' }
        }
        stage('Docker Run') {
            steps { sh 'docker run --rm simple-calculator:latest' }
        }
    }
    post {
        always {
            junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
            archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true
        }
    }
}