pipeline {
    agent any
    environment {
        JAVA_HOME = 'C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot'
    }
    stages {
        stage('Build with Maven') {
            steps {
                bat '"C:\\Users\\Paves\\Desktop\\devops\\apache-maven-3.10.3\\bin\\mvn.cmd" -version'
                bat '"C:\\Users\\Paves\\Desktop\\devops\\apache-maven-3.10.3\\bin\\mvn.cmd" clean package'
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
    post {
        success { echo 'Week 11 pipeline completed successfully!' }
        failure { echo 'Pipeline failed. Check the console output.' }
    }
}