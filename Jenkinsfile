pipeline {
    agent any
    tools {
        jdk 'jdk25'
        maven 'maven3'
    }
    stages {
        stage('Checkout')   { steps { checkout scm } }
        stage('Build')      { steps { sh 'mvn clean compile' } }
        stage('Unit Tests') { steps { sh 'mvn test' } }
        stage('Package')    { steps { sh 'mvn package -DskipTests' } }
    }
    post {
        always {
            junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
            archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true
        }
    }
}