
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
                    git log -1 --oneline
                    mvn -version
                '''
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }

            post {
                always {
                    junit '**/target/surefire-reports/TEST-*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Archive Artifact') {
            steps {
                sh 'ls -lh webapp/target/*.war'

                archiveArtifacts(
                    artifacts: 'webapp/target/*.war',
                    fingerprint: true
                )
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
