pipeline {
    agent any
    stages {
        stage('git checkout') {
            steps {
                git branch: 'main', url:'https://github.com/Sushmaa123/python.git'
            }
        }
        stage('excute python code') {
            steps {
                sh 'python3 app.py'
            }
        }
        stage('message') {
            steps {
                echo 'python code executed successfully'
            }
        }
    }
}