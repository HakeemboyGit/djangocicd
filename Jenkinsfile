
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        APP_NAME = 'employee_management'
        APP_DIR = '/opt/djangoapps/djcicd'
        SERVER_IP = '192.168.50.4'
        DEPLOY_USER = 'deploy'
        SERVICE_NAME = 'djcicd'
        SSH_CREDENTIAL = 'django_deploy_key'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python Setup') {
            steps {
                sh '''
                    python3 -m venv ci-venv
                    ci-venv/bin/pip install --upgrade pip
                    ci-venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Django Tests') {
            steps {
                sh '''
                    ci-venv/bin/python manage.py check
                    ci-venv/bin/python manage.py test
                '''
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: [SSH_CREDENTIAL]) {

                    sh '''
                        set -eu

                        ssh -o BatchMode=yes \
                            ${DEPLOY_USER}@${SERVER_IP} \
                            "mkdir -p ${APP_DIR}"

                        rsync -az --delete \
                            --exclude='.git/' \
                            --exclude='ci-venv/' \
                            --exclude=venv/   \
                            ./ ${DEPLOY_USER}@${SERVER_IP}:${APP_DIR}/
                    '''

                    sh '''
                        ssh ${DEPLOY_USER}@${SERVER_IP} \
                          "APP_DIR='${APP_DIR}' SERVICE='${SERVICE_NAME}' bash -s" <<'REMOTE'
                        set -eu

                        cd "$APP_DIR"

                        ./venv/bin/pip install -r requirements.txt

                        ./venv/bin/python manage.py migrate --noinput

                        ./venv/bin/python manage.py collectstatic --noinput

                        sudo /usr/bin/systemctl restart "$SERVICE"

                        sudo /usr/bin/systemctl is-active "$SERVICE"
REMOTE
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    ssh ${DEPLOY_USER}@${SERVER_IP} \
                      "sudo /usr/bin/systemctl is-active ${SERVICE_NAME}"

                    curl --fail --retry 5 --retry-delay 2 \
                      http://${SERVER_IP}/
                '''
            }
        }
    }

    post {
        success {
            echo 'Django deployment successful!'
        }

        failure {
            echo 'CI/CD pipeline failed. Check Jenkins console output.'
        }

        always {
            sh 'rm -rf ci-venv || true'
        }
    }
}
