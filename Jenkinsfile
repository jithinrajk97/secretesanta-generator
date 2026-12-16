pipeline {
    agent any

    options {
        timeout(time: 10, unit: 'MINUTES')
        disableConcurrentBuilds()
        timestamps()
    }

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
                // -B = no extra logs, -DskipTests = test skip cheythu fast aakkam
                sh 'mvn -B clean package -DskipTests'
            }
        }
    }

    post {
        success {
            emailext(
                subject: "Build SUCCESS - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Build success aayi. Job: ${env.JOB_NAME}, Build: ${env.BUILD_NUMBER}",
                to: "jithinraj.k97@gmail.com"
            )
        }
        failure {
            emailext(
                subject: "Build FAILED - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Build fail aayi. Console nokkuka: ${env.BUILD_URL}",
                to: "jithinraj.k97@gmail.com"
            )
        }
    }
}
