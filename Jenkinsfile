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
        // Jenkins build kazhinjalum app kill cheyyathirikkan
        BUILD_ID = 'dontKillMe'
        JENKINS_NODE_COOKIE = 'dontKillMe'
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

        stage('Run') {
            steps {
                sh '''
                    echo "=== JAR file nokkunnu ==="
                    ls -lh target/*.jar

                    echo "=== Pazhaya app undenkil kill cheyyunnu ==="
                    pkill -f secretsanta || true
                    sleep 2

                    echo "=== App 8081 portil start cheyyunnu ==="
                    JAR_FILE=$(ls target/*.jar | head -n 1)
                    nohup java -jar $JAR_FILE --server.port=8081 > app.log 2>&1 &
                    echo $! > app.pid

                    sleep 10
                    echo "=== App run aayo ennu nokkunnu ==="
                    curl -s http://localhost:8081
                    echo ""
                    echo "=== App process ==="
                    ps -p $(cat app.pid) || cat app.log
                '''
            }
        }

        stage('Check with IP') {
            steps {
                sh '''
                    echo "=== EC2 Public IP ==="
                    curl -s ifconfig.me
                    echo ""
                    echo "=== IP vechu check cheyyan ulla link ==="
                    echo "http://$(curl -s ifconfig.me):8081"
                    echo ""
                    echo "=== IP vechu curl cheyyunnu ==="
                    curl -s http://$(curl -s ifconfig.me):8081 | head -n 20
                '''
            }
        }
    }

    post {
        success {
            emailext(
                subject: "Build SUCCESS - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Build success aayi. Job: ${env.JOB_NAME}, Build: ${env.BUILD_NUMBER}, Link: http://13.239.14.156:8081",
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
