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
        stage('GIT') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { dir('backend') { sh 'mvn clean compile' } }
        }
        stage('Tests') {
            steps { dir('backend') { sh 'mvn test' } }
            post {
                always {
                    junit 'backend/target/surefire-reports/*.xml'
                }
            }
        }
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn sonar:sonar'
                    }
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
        stage('Package') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
        }
    }
    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar'
        }
    }
}
