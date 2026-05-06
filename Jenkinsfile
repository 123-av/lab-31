pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker compose -f docker-compose.yml build'
            }
        }

        stage('Run Services') {
            steps {
                sh 'docker compose -f docker-compose.yml up -d'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker compose -f docker-compose.yml ps
                    docker ps --filter "name=lab27-backend" --filter "name=lab27-frontend"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker compose -f docker-compose.yml down || true'
        }
        success {
            echo '✅ lab27 pipeline completed successfully.'
        }
        failure {
            echo '❌ lab27 pipeline failed. Inspect Jenkins logs.'
        }
    }
}