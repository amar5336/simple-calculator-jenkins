
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven3'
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

            emailext(
                subject: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
Hello,

Your Jenkins build completed successfully!

Project: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: SUCCESS

Check the build details:
${env.BUILD_URL}

Regards,
Jenkins
""",
                to: 'codemania5336@gmail.com'
            )
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'

            emailext(
                subject: "FAILED: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
Hello,

Your Jenkins build has failed.

Project: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: FAILURE

Check the build details:
${env.BUILD_URL}

Regards,
Jenkins
""",
                to: 'codemania5336@gmail.com'
            )
        }
    }
}
