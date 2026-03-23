pipeline {
    agent any

    tools {
        jdk 'JDK'
        maven 'maven'
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/luffykap/mymaven.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
    }

    post {
        success {
            echo 'Build Successful ✅'
        }
        failure {
            echo 'Build Failed ❌'
        }
    }
}
