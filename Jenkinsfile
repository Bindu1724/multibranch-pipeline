pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t 9502651497/multibranch:train1 .'
            }
        }
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name train1 -p 4444:80 9502651497/multibranch:train1'
            }
        }
    }
}
