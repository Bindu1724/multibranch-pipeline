pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t 9502651497/multibranch:bus1 .'
            }
        }
        
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name bus1 -p 6666:80 9502651497/multibranch:bus1'
            }
        }
    }
}
