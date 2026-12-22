
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        REG_NO = 'FA23-BSE-069'
        IMAGE_NAME = 'shopcalc-69'
        CONTAINER_NAME = 'shopcalc-69'
        APP_PORT = '8069'
        EXPECTED_5 = '44'
        EXPECTED_10 = '84'
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar',
                                 fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    --label project="$IMAGE_NAME" \
                    -t "$IMAGE_NAME:$BUILD_NUMBER" .
                '''
            }
        }

        stage('Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Approve application deployment?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker rm -f "$CONTAINER_NAME"
                    fi

                    docker run -d \
                    --name "$CONTAINER_NAME" \
                    --restart unless-stopped \
                    -p "$APP_PORT:8080" \
                    -e REG_NO="$REG_NO" \
                    "$IMAGE_NAME:$BUILD_NUMBER"
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    curl -fsS --retry 10 --retry-connrefused \
                        --retry-delay 2 \
                        "http://localhost:$APP_PORT/health"

                    RESULT1=$(curl -fsS "http://localhost:$APP_PORT/score?x=5")
                    RESULT2=$(curl -fsS "http://localhost:$APP_PORT/score?x=10")

                    echo "Registration: $REG_NO"
                    echo "Build number: $BUILD_NUMBER"

                    echo "Input 5: Expected $EXPECTED_5, Actual $RESULT1"
                    echo "Input 10: Expected $EXPECTED_10, Actual $RESULT2"

                    test "$RESULT1" = "$EXPECTED_5"
                    test "$RESULT2" = "$EXPECTED_10"

                    echo "Both smoke tests passed."
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed.'
        }

        aborted {
            echo 'Pipeline aborted.'
        }

        always {
            sh 'docker image prune -af --filter "label=project=$IMAGE_NAME"'
        }
    }
}
