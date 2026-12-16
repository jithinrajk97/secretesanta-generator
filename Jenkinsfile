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
                sh 'mvn -B clean package -DskipTests'
            }
        }

        stage('Run') {
            steps {
                sh '''
                    ls -lh target/*.jar
                    pkill -f secretsanta || true
                    sleep 2
                    JAR_FILE=$(ls target/*.jar | head -n 1)
                    nohup java -jar $JAR_FILE --server.port=8081 > app.log 2>&1 &
                    sleep 10
                    curl -s http://localhost:8081 || cat app.log
                '''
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
