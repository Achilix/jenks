pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/Achilix/jenks.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'pip3 install -r requirements.txt --break-system-packages'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'pytest'
            }
        }

        stage('SCA Scan') {
            steps {
                sh '''dependency-check.sh \
                    --project "TP-Jenkins" \
                    --scan . \
                    --format HTML \
                    --out ./dependency-check-report \
                    --noupdate \
                    --disableAssembly \
                    --disableNodeJS \
                    --disablePyPkg \
                    --disablePyDist'''
            }
            post {
                always {
                    publishHTML(target: [
                        allowMissing: true,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'dependency-check-report',
                        reportFiles: 'dependency-check-report.html',
                        reportName: 'OWASP Dependency-Check Report'
                    ])
                }
            }
        }
    }

    post {
        failure {
            echo 'Build failed due to errors or vulnerabilities'
        }
        success {
            echo 'Pipeline completed successfully'
        }
    }
}
