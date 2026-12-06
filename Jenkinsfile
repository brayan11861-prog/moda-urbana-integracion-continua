
pipeline {
    agent any

    stages {

        stage('Verificar herramientas') {
            steps {
                sh '''
                    echo "===== VERIFICANDO HERRAMIENTAS ====="
                    java -version
                    mvn -version
                    docker --version
                    git --version
                '''
            }
        }

        stage('Compilar proyecto') {
            steps {
                echo 'Compilando proyecto MODA URBANA...'
                sh 'mvn -B clean package'
            }
        }

        stage('Construir imagen Docker') {
            steps {
                echo 'Construyendo imagen Docker...'
                sh 'docker build -t moda-urbana-app:${BUILD_NUMBER} .'
            }
        }
    }

    post {
        success {
            echo 'MODA URBANA: Pipeline ejecutado correctamente.'
        }

        failure {
            echo 'MODA URBANA: Se produjo un error en el Pipeline.'
        }

        always {
            echo 'Finalizo la ejecucion del Pipeline.'
        }
    }
}
