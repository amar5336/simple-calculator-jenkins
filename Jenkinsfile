
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {
        stage('SCM Synchronization') {
            steps {
                echo '📥 Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo '🔍 Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo '⚙️ Compiling class layers and verifying test logic stability...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo '📊 Publishing Unit Test trends to Jenkins Dashboard...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube analysis completed!'

            slackSend(
                channel: '#lab10',
                color: 'good',
                message: """
SUCCESS: ${env.JOB_NAME}

Build Number: #${env.BUILD_NUMBER}
Build Status: SUCCESS

Build URL: ${env.BUILD_URL}

All stages completed successfully!
"""
            )
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'

            slackSend(
                channel: '#lab10',
                color: 'danger',
                message: """
BUILD FAILED: ${env.JOB_NAME}

Build Number: #${env.BUILD_NUMBER}
Build Status: FAILURE

Build URL: ${env.BUILD_URL}

Please check the Jenkins Console Output.
"""
            )
        }
    }
}
