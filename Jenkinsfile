pipeline {
    agent any  // Runs on any available agent

    environment {
        // Set environment variables if needed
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
                // Example for Node.js project
                sh 'npm install'
                sh 'npm run build'
                
                // Example for PHP/Laravel
                // sh 'composer install --no-dev'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                // Node.js example
                sh 'npm test'
                
                // PHP/Laravel example
                // sh './vendor/bin/phpunit'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to server..."
                // Example: copy files to remote server
                sh """
                    rsync -avz --exclude='.git/' ./ ${DEPLOY_SERVER}:${DEPLOY_PATH}
                """

                // Optional: run migration or restart service
                // sh "ssh ${DEPLOY_SERVER} 'cd ${DEPLOY_PATH} && php artisan migrate --force'"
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
