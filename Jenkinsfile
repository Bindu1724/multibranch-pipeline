pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t 9502651497/multibranch:bank3 .'
            }
        }
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name bank3 -p 5555:80 9502651497/multibranch:bank3'
            }
        }
    }
}
