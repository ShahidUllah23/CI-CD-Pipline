pipeline {
    agent any  

    environment {
        APP_NAME = "MyApp"
        DEPLOY_SERVER = "user@your-server-ip"
        DEPLOY_PATH = "/var/www/myapp"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out source code..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building the project..."
                // no npm install needed since no package.json
                sh 'node app.js'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // if no tests, just skip or echo
                echo "No tests to run"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to server..."
                sh """
                    rsync -avz --exclude='.git/' ./ ${DEPLOY_SERVER}:${DEPLOY_PATH}
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }
        failure {
            echo "Pipeline failed. Check the logs."
        }
    }
}
