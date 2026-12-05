pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        APP_NAME = 'hello-world'
        DEPLOY_ENV = 'DEV'
        MAVEN_HOME = '/opt/maven'
        PATH = "${MAVEN_HOME}/bin:${env.PATH}"
    }

    stages {
        stage('Application Details') {
            steps {
                echo "Application: ${APP_NAME}"
                echo "Environment: ${DEPLOY_ENV}"
                echo "Build Number: ${env.BUILD_NUMBER}"
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Workspace') {
            steps {
                sh '''
                    pwd
                    ls -la
                    git branch --show-current
                    git log -1 --oneline
                    mvn -version
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
