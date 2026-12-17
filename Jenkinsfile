pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t 9502651497/multibranch:bank1 .'
            }
        }
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name bank1 -p 2222:80 9502651497/multibranch:bank1'
            }
        }
    }
}
