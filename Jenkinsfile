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
                checkout scm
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
}
