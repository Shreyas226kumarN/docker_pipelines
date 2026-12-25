
pipeline {
    agent any

    environment {
        REGISTRY = 'localhost:5001'
        IMAGE_NAME = 'python-app'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Python application...'
                bat 'python --version'
                bat 'python -m py_compile app.py'
            }
        }
       stage('Check Docker') {
    steps {
        bat '"C:\\Users\\WELCOME\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
    }
}

        stage('3. Build & Tag Docker Image') {
    steps {
        echo 'Building Docker image...'

        bat '"C:\\Users\\WELCOME\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -f dockerfile -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'

        bat '"C:\\Users\\WELCOME\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" tag %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% %REGISTRY%/%IMAGE_NAME%:latest'
    }
}

       stage('4. Push Image to Registry') {
    steps {
        echo 'Pushing Docker image...'

        bat '"C:\\Users\\WELCOME\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'

        bat '"C:\\Users\\WELCOME\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push %REGISTRY%/%IMAGE_NAME%:latest'
    }
}
    }

    post {
        success {
            echo 'Pipeline succeeded!'
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
