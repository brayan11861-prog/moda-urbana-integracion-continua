
pipeline {
    agent any

    stages {

        stage('Verificar herramientas') {
            steps {
                sh '''
                    echo "===== MODA URBANA ====="
                    java -version
                    mvn -version
                    docker --version
                '''
            }
        }

        stage('Compilar proyecto') {
            steps {
                echo 'Compilando proyecto...'
                sh 'mvn -B clean package'
            }
        }

        stage('Construir imagen Docker') {
            steps {
                echo 'Construyendo imagen...'
                sh 'docker build -t moda-urbana-app:${BUILD_NUMBER} .'
            }
        }

        stage('Verificar Docker') {
            steps {
                sh 'docker images'
            }
        }
    }

    post {
        success {
            echo 'MODA URBANA: Integracion continua exitosa.'
        }

        failure {
            echo 'MODA URBANA: Error en el Pipeline.'
        }
    }
}

