pipeline {
    agent any

    options {
        timeout(time: 10, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    triggers {
        githubPush()
    }

    environment {
        IMAGE      = 'sufwanamir/devops-assignment4-taskflow'
        KUBECONFIG = '/etc/rancher/k3s/k3s.yaml'
        NAMESPACE  = 'taskflow'
        DEPLOYMENT = 'taskflow-web'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.TAG = "${BUILD_NUMBER}-" + sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                }
                sh 'echo "Image tag: $TAG, RESPONSE_DELAY: $(cat RESPONSE_DELAY)"'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t "$IMAGE:$TAG" -t "$IMAGE:latest" .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_TOKEN')]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push --quiet "$IMAGE:$TAG"
                        docker push --quiet "$IMAGE:latest"
                    '''
                }
            }
        }

        stage('Deploy to K3s') {
            steps {
                sh '''
                    kubectl -n "$NAMESPACE" set image "deployment/$DEPLOYMENT" web="$IMAGE:$TAG"
                    kubectl -n "$NAMESPACE" rollout status "deployment/$DEPLOYMENT" --timeout=240s
                    kubectl -n "$NAMESPACE" get pods -o wide
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'curl --fail --silent --show-error --max-time 30 --retry 5 --retry-delay 2 --retry-all-errors -o /dev/null -w "Home page: HTTP %{http_code} in %{time_total}s\\n" http://localhost:30080/'
            }
        }
    }

    post {
        always {
            sh '''
                docker logout || true
                docker image rm "$IMAGE:$TAG" || true
                docker image prune -f || true
            '''
        }
    }
}
