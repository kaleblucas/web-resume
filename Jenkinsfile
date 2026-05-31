pipeline {
    agent any

    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Git branch to build')
    }

    environment {
        DEPLOY_HOST = 'root@192.168.4.109'
        SERVICE_DIR = '/opt/services/portfolio'
        CONTAINER   = 'web-resume'
    }

    stages {
        stage('Pull') {
            steps {
                sh """
                    ssh ${DEPLOY_HOST} '
                        cd ${SERVICE_DIR}
                        git fetch origin
                        git checkout ${params.BRANCH}
                        git reset --hard origin/${params.BRANCH}
                    '
                """
            }
        }

        stage('Build') {
            steps {
                sh """
                    ssh ${DEPLOY_HOST} 'cd ${SERVICE_DIR} && docker compose build'
                """
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    ssh ${DEPLOY_HOST} 'cd ${SERVICE_DIR} && docker compose up -d'
                """
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5
                    curl -sf --max-time 10 https://kaleblucas.com > /dev/null
                    curl -sf --max-time 10 https://kaleblucas.com/api/skills > /dev/null
                    curl -sf --max-time 10 https://kaleblucas.com/api/experience > /dev/null
                '''
            }
        }
    }
}
