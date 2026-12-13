
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh 'docker build -t welcome-qa-batch7:latest .'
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
                        docker tag welcome-qa-batch7:latest \
                        $DOCKER_USER/welcome-qa-batch7:latest

                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_USER/welcome-qa-batch7:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        kubectl set image deployment/welcome-qa-batch7 \
                        welcome-qa-batch7=$DOCKER_USER/welcome-qa-batch7:latest \
                        -n jenkins-demo

                        kubectl rollout status deployment/welcome-qa-batch7 \
                        -n jenkins-demo --timeout=120s
                    '''
                }
            }
        }
    }

    post {
        failure {
            echo 'Deployment failed! Starting Kubernetes rollback...'

            sh '''
                kubectl rollout undo deployment/welcome-qa-batch7 \
                -n jenkins-demo

                kubectl rollout status deployment/welcome-qa-batch7 \
                -n jenkins-demo --timeout=120s
            '''

            echo 'Rollback completed.'
        }
    }
}
