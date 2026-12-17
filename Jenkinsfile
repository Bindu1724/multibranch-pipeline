pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t 9502651497/multibranch:bus .'
            }
        }
        
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name bus -p 2222:80 9502651497/multibranch:bus'
            }
        }
    }
}
