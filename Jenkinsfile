
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }
    triggers {
    githubPush()
}

    environment {
    APP_NAME = 'hello-world'
    DEPLOY_ENV = 'DEV'
    MAVEN_HOME = '/opt/maven'
    PATH = "${MAVEN_HOME}/bin:${env.PATH}"

    TOMCAT_URL = 'http://172.31.38.135:8080'
    TOMCAT_CREDENTIALS_ID = 'tomcat_deployer'
    CONTEXT_PATH = '/webapp'
    WAR_FILE = 'webapp/target/webapp.war'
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

stage('Validate Tomcat Credentials') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: env.TOMCAT_CREDENTIALS_ID,
                usernameVariable: 'TOMCAT_USER',
                passwordVariable: 'TOMCAT_PASSWORD'
            )
        ]) {
            sh '''
                set +x

                echo "Validating Tomcat Manager access..."

                RESPONSE=$(curl --fail --silent --show-error \
                    --connect-timeout 10 \
                    --max-time 30 \
                    --user "$TOMCAT_USER:$TOMCAT_PASSWORD" \
                    "$TOMCAT_URL/manager/text/list")

                echo "$RESPONSE"

                echo "$RESPONSE" | grep -q '^OK -'

                echo "Tomcat credential validation successful."
            '''
        }
    }
}

stage('Deploy to Tomcat') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: env.TOMCAT_CREDENTIALS_ID,
                usernameVariable: 'TOMCAT_USER',
                passwordVariable: 'TOMCAT_PASSWORD'
            )
        ]) {
            sh '''
                set +x

                echo "Starting deployment to Tomcat..."
                echo "Environment: $DEPLOY_ENV"
                echo "Application: $APP_NAME"
                echo "Artifact: $WAR_FILE"
                echo "Context: $CONTEXT_PATH"

                test -s "$WAR_FILE"

                RESPONSE=$(curl --fail --silent --show-error \
                    --connect-timeout 10 \
                    --max-time 120 \
                    --user "$TOMCAT_USER:$TOMCAT_PASSWORD" \
                    --upload-file "$WAR_FILE" \
                    "$TOMCAT_URL/manager/text/deploy?path=$CONTEXT_PATH&update=true")

                echo "$RESPONSE"

                echo "$RESPONSE" | grep -q '^OK -'

                echo "Tomcat deployment successful."
            '''
        }
    }
}


stage('Smoke Test') {
    steps {
        sh '''
            echo "Starting post-deployment smoke test..."

            APP_URL="$TOMCAT_URL$CONTEXT_PATH/invalid-health-check"

            echo "Testing application: $APP_URL"

            HTTP_STATUS=$(curl --silent --show-error \
                --connect-timeout 10 \
                --max-time 30 \
                --output /dev/null \
                --write-out "%{http_code}" \
                "$APP_URL")

            echo "HTTP Status: $HTTP_STATUS"

            if [ "$HTTP_STATUS" = "200" ]; then
                echo "Smoke test passed."
            else
                echo "Smoke test failed."
                exit 1
            fi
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
