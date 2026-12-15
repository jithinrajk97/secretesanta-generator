pipeline {
    agent any

    tools {
        jdk 'jdk-demo'
        maven 'mvn-test'
    }

    environment {
        EMAIL_TO = 'jithinraj.k97@gmail.com'
    }

    stages {
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
    }

    post {
        success {
            emailext(
                subject: "Build SUCCESS - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Build success aayi. Job: ${env.JOB_NAME}, Build: ${env.BUILD_NUMBER}",
                to: "${EMAIL_TO}"
            )
        }
        failure {
            emailext(
                subject: "Build FAILED - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Build fail aayi. Jenkinsil console nokkuka: ${env.BUILD_URL}",
                to: "${EMAIL_TO}"
            )
        }
    }
}
