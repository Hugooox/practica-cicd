pipeline {
    agent any

    triggers { pollSCM('* * * * *') }
    options { disableConcurrentBuilds() }

    environment {
        APP_REPO   = 'https://github.com/Hugooox/virtualtabletop.git'
        TAG        = "${BUILD_NUMBER}"
        KUBECONFIG = '/var/jenkins_home/.kube/config'
    }

    stages {
        stage('Clonar aplicacion') {
            steps {
                dir('app') {
                    git url: env.APP_REPO, branch: 'main'
                }
            }
        }
        stage('Construir imagen') {
            steps { sh 'docker compose build' }
        }
        stage('Desplegar en Docker') {
            steps {
                sh 'docker compose down'
                sh 'docker compose up -d --wait'
            }
        }
        stage('Desplegar en Kubernetes') {
            steps {
                sh 'sed "s/__TAG__/$TAG/" k8s.yaml | kubectl --context docker-desktop apply -f -'
                sh 'kubectl --context docker-desktop rollout status deployment/vtt --timeout=300s'
                sh 'kubectl --context docker-desktop get pods,svc -o wide'
            }
        }
    }
}
