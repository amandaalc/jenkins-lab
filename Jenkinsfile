pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Compilando...'
                sh 'uname -a'
            }
        }
        stage('Test') {
            steps {
                echo 'Testando...'
                sh 'ls -la'
            }
        }
        stage('Deploy') {
            when { branch 'main' }
            steps {
                echo 'Deploy simulado na main'
            }
        }
    }
    post {
        failure { echo 'Pipeline falhou, verifique o log do estágio.' }
        always  { echo "Resultado: ${currentBuild.currentResult}" }
    }
}