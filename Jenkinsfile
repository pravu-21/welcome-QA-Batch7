
pipeline {
    agent any

    environment {
        APP_NAME = 'welcome-qa-batch7'
        NAMESPACE = 'jenkins-demo'
        DOCKER_IMAGE = 'welcome-qa-batch7'
    }

    stages {

        stage('Build') {
            steps {
                sh '''
                    DOCKER_BUILDKIT=0 docker build \
                    -t ${DOCKER_IMAGE}:latest .
                '''
            }
        }

        stage('Docker Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        set -e

                        docker tag ${DOCKER_IMAGE}:latest \
                        $DOCKER_USER/${DOCKER_IMAGE}:latest

                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_USER/${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    env.DEPLOY_ATTEMPTED = 'true'
                }

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        kubectl set image deployment/${APP_NAME} \
                        ${APP_NAME}=$DOCKER_USER/${DOCKER_IMAGE}:latest \
                        -n ${NAMESPACE}

                        kubectl rollout status deployment/${APP_NAME} \
                        -n ${NAMESPACE} --timeout=120s
                    '''
                }
            }
        }
    }

    post {
        failure {
            script {
                if (env.DEPLOY_ATTEMPTED == 'true') {
                    sh '''
                        set +e

                        REVISION_COUNT=$(kubectl rollout history \
                            deployment/${APP_NAME} \
                            -n ${NAMESPACE} 2>/dev/null | \
                            grep -c '^[0-9]' || true)

                        if [ "$REVISION_COUNT" -ge 2 ]; then
                            kubectl rollout undo deployment/${APP_NAME} \
                                -n ${NAMESPACE}

                            kubectl rollout status deployment/${APP_NAME} \
                                -n ${NAMESPACE} --timeout=120s
                        fi
                    '''
                }
            }
        }
    }
}
