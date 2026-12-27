pipeline {
    agent { label 'home-server' }

    environment {
        COMPOSE_PROJECT_NAME = "shahir-portfolio"
    }

    stages {

        stage('Stop Existing Stack') {
            steps {
                // Secrets live in ~/shahir-portfolio.env on the server (chmod 600), outside the
                // workspace so a clean checkout can't lose them.
                sh '''
                    if [ ! -f "$HOME/shahir-portfolio.env" ]; then
                        echo "Missing ~/shahir-portfolio.env -- see .env.example" >&2
                        exit 1
                    fi
                    install -m 600 "$HOME/shahir-portfolio.env" .env
                '''
                sh '''
                    docker compose down --remove-orphans || true
                '''
            }
        }

        stage('Build Images') {
            parallel {
                stage('Build Backend') {
                    steps {
                        sh '''
                            docker compose build backend
                        '''
                    }
                }

                stage('Build Frontend') {
                    steps {
                        sh '''
                            docker compose build frontend
                        '''
                    }
                }
            }
        }

        stage('Start Stack') {
            steps {
                sh '''
                    docker compose up -d
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sleep 20

                    curl -f http://localhost:8085 >/dev/null

                    echo "Portfolio deployment successful!"
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully!'
        }

        failure {
            echo 'Deployment failed.'
        }

        always {
            sh '''
                docker image prune -f || true
            '''
        }
    }
}