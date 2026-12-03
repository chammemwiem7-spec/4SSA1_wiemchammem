pipeline {
    agent any

    tools {
        maven 'M3'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/chammemwiem7-spec/4SSA1_wiemchammem.git'
            }
        }
        stage('Clean') {
            steps { dir('backend') { sh 'mvn clean' } }
        }
        stage('Compile') {
            steps { dir('backend') { sh 'mvn compile' } }
        }
        stage('Unit Tests') {
            steps { dir('backend') { sh 'mvn test' } }
        }
        stage('Package JAR') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
            post {
                success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true }
            }
        }
    }
}
