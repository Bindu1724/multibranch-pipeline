pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t 9502651497/multibranch:train .'
            }
        }
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name train -p 3333:80 9502651497/multibranch:train'
            }
        }
    }
}
