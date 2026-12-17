pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t 9502651497/multibranch:bank .'
            }
        }
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name bank -p 1111:80 9502651497/multibranch:bank'
            }
        }
    }
}
