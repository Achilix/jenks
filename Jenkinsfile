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
                catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                    sh '''dependency-check.sh \
                        --project "TP-Jenkins" \
                        --scan . \
                        --format XML \
                        --format HTML \
                        --out ./dependency-check-report \
                        --noupdate \
                        --disableAssembly \
                        --disableNodeJS \
                        --disablePyPkg \
                        --disablePyDist'''
                }
            }
            post {
                always {
                    dependencyCheckPublisher(
                        pattern: 'dependency-check-report/dependency-check-report.xml',
                        failedTotalCritical: 0,
                        unstableTotalHigh: 5
                    )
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
        unstable {
            echo 'Pipeline unstable - vulnerabilities detected'
        }
    }
}
