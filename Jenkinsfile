pipeline {
    agent any
    tools {
        jdk 'jdk-demo'
        maven 'mvn-test'
    }

    environment {
        IMAGE_NAME = 'jithinraj97/secretsanta'
    }

    stages {
        stage('git-checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/jithinrajk97/secretsanta-generator.git'
            }
        }

        stage('Code-Compile') {
            steps {
                sh "mvn clean compile"
            }
        }

        stage('Unit Tests') {
            steps {
                sh "mvn test"
            }
        }

        stage('Code-Build') {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t $IMAGE_NAME:latest ."
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $IMAGE_NAME:latest'
                    sh 'docker logout'
                }
            }
        }

        stage('Run on EC2') {
            steps {
                sh 'docker rm -f secretsanta-app || true'
                sh 'docker run -d --name secretsanta-app -p 8081:8080 $IMAGE_NAME:latest'
                sh 'docker ps'
            }
        }
    }

    post {
        always {
            emailext (
                subject: "Pipeline Status: ${BUILD_NUMBER}",
                body: '''<html><body><p>Build Status: ${BUILD_STATUS}</p><p>Build Number: ${BUILD_NUMBER}</p><p>Check <a href="${BUILD_URL}">console output</a>.</p></body></html>''',
                to: 'jithinraj.k97@gmail.com',
                from: 'jenkins@example.com',
                replyTo: 'jenkins@example.com',
                mimeType: 'text/html'
            )
        }
    }
}
