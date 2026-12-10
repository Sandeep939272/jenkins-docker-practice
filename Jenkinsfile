pipeline{
    agent any

    environment {
        IMAGE_NAME= 'jenkins-practice'
        IMAGE_TAG= 'v1'
    }
    
    stages{
        stage('build docker image'){
            steps{
                bat 'docker build -t %IMAGE_NAME%:%IMGAE_TAG% .'


            }
        }
    }
}