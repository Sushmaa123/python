pipeline {
    agent any

    stages {

        stage('Get Code from GitHub') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sushmaa123/python.git'
            }
        }

        stage('Run Python Code') {
            steps {
                sh 'python3 app.py'
            }
        }

        stage('notification') {
            steps {
                echo 'code executed successfully'
            }
        }
    }
}