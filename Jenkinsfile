pipeline {
    agent any

    tools {
        nodejs 'Node18'   // must match name set in Jenkins > Tools > NodeJS
    }

    environment {
        APP_NAME_DEV  = 'react-app-dev'
        APP_NAME_PROD = 'react-app-prod'
        PORT_DEV      = '3001'
        PORT_PROD     = '3002'
        BUILD_DIR     = "${WORKSPACE}/build"
    }

    stages {

        stage('Install') {
            steps {
                echo "Installing dependencies..."
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                echo "Building React app..."
                sh 'npm run build'
            }
        }

        stage('Deploy - DEV') {
            when {
                branch 'dev'
            }
            steps {
                echo "Deploying to DEV on port ${PORT_DEV}..."
                sh """
                    # Stop existing process if running
                    pm2 stop ${APP_NAME_DEV} || true
                    pm2 delete ${APP_NAME_DEV} || true

                    # Serve the build folder on port 3001
                    pm2 start serve \
                        --name ${APP_NAME_DEV} \
                        -- -s ${BUILD_DIR} -l ${PORT_DEV}

                    pm2 save
                """
            }
        }

        stage('Deploy - PROD') {
            when {
                branch 'prod'
            }
            steps {
                echo "Deploying to PROD on port ${PORT_PROD}..."
                sh """
                    pm2 stop ${APP_NAME_PROD} || true
                    pm2 delete ${APP_NAME_PROD} || true

                    pm2 start serve \
                        --name ${APP_NAME_PROD} \
                        -- -s ${BUILD_DIR} -l ${PORT_PROD}

                    pm2 save
                """
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful on branch: ${env.BRANCH_NAME}"
        }
        failure {
            echo "❌ Pipeline failed on branch: ${env.BRANCH_NAME}"
        }
    }
}