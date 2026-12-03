pipeline {
    agent any
    triggers {
        githubPush()
    }
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Maven Clean') {
            steps { dir('backend') { sh 'mvn clean' } }
        }
        stage('Maven Compile') {
            steps { dir('backend') { sh 'mvn compile' } }
        }
        stage('Maven Test') {
            steps { dir('backend') { sh 'mvn test' } }
        }
        stage('Maven Package') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
        }
    }
    post {
        success { archiveArtifacts artifacts: 'backend/target/*.jar' }
    }
}
