pipeline {
    agent any
    triggers {
        cron('''TZ=Asia/Kolkata
30 18 21 12 *''')
    }
    environment {
        JMETER = 'C:\\apache-jmeter-5.6.3\\apache-jmeter-5.6.3\\bin\\jmeter.bat'
        RESULTS = "C:\\apache-jmeter-5.6.3\\Results\\${env.BUILD_NUMBER}"
    }
    stages {
        stage('Run JMeter tests') {
            steps {
                bat 'if not exist "%RESULTS%" mkdir "%RESULTS%"'
                script {
                    def tests = [
                        'BlazeDemo_IF_Controller', 'Blazedemo',
                        'ChooseFlights', 'ChooseFlights_correlated',
                        'Jpetstore_with_csv_config', 'Launch-OrangeHRM',
                        'functional_test', 'functional_test_mode', 'jenkinsTest'
                    ]
                    for (t in tests) {
                        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                            bat """
                            call "%JMETER%" -n -f -t "${t}.jmx" -l "%RESULTS%\\${t}.jtl" -j "%RESULTS%\\${t}.log"
                            if errorlevel 1 exit /b 1
                            if not exist "%RESULTS%\\${t}.jtl" exit /b 1
                            findstr /c:",false," "%RESULTS%\\${t}.jtl" && exit /b 1
                            exit /b 0
                            """
                        }
                    }
                }
            }
        }
    }
    post {
        always {
            bat 'if exist results rmdir /s /q results'
            bat 'xcopy "%RESULTS%" results\\ /e /i /y'
            archiveArtifacts artifacts: 'results/**', allowEmptyArchive: true
            emailext(
                to: 'vasuvemu@gmail.com',
                subject: "${env.JOB_NAME} #${env.BUILD_NUMBER}: ${currentBuild.currentResult}",
                body: """Build result: ${currentBuild.currentResult}
Results folder: ${env.RESULTS}
Details: ${env.BUILD_URL}""",
                attachLog: true,
                attachmentsPattern: 'results/*.jtl'
            )
        }
    }
}