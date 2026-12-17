
pipeline {
    agent {
        label 'dotnet'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checkout stage'
                checkout scm
            }
        }

        stage('Verify Build Environment') {
            steps {
                echo 'Running on Jenkins Build Agent'
                sh 'hostname'
                sh 'java -version'
                sh 'dotnet --version'
            }
        }

        stage('Restore') {
            steps {
                sh 'dotnet restore'
            }
        }

        stage('Build') {
            steps {
                sh 'dotnet build --no-restore'
            }
        }

        stage('Test') {
            steps {
                sh 'dotnet test --no-build'
            }
        }
    }
}
