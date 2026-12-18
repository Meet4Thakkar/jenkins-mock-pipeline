pipeline {
    agent any
    triggers { pollSCM('* * * * *') }   // polls every minute; fine for a short demo
    stages {
        stage('Build') {
            steps {
                echo 'Task: Compile and package the code into an artifact'
                echo 'Tool: Maven'
            }
        }
        stage('Unit and Integration Tests') {
            steps {
                echo 'Task: Run unit tests, then integration tests between components'
                echo 'Tools: JUnit (unit), Selenium / Postman (integration)'
            }
        }
        stage('Code Analysis') {
            steps {
                echo 'Task: Static analysis for code quality and standards'
                echo 'Tool: SonarQube / SonarCloud'
            }
        }
        stage('Security Scan') {
            steps {
                echo 'Task: Scan code and dependencies for vulnerabilities'
                echo 'Tool: OWASP Dependency-Check / Snyk'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Task: Deploy the app to the staging server'
                echo 'Tool: AWS CodeDeploy / Ansible (target: AWS EC2 staging)'
            }
        }
        stage('Integration Tests on Staging') {
            steps {
                echo 'Task: Run integration tests in the production-like staging environment'
                echo 'Tool: Selenium / Postman (Newman)'
            }
        }
        stage('Deploy to Production') {
            steps {
                echo 'Task: Deploy the app to the production server'
                echo 'Tool: AWS CodeDeploy / Ansible (target: AWS EC2 production)'
            }
        }
    }
}
