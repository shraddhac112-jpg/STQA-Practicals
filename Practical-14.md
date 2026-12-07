
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Starting Java Build'
                bat 'javac HelloWorld.java'
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Java Application'
                bat 'java HelloWorld'
                echo 'Test Successful'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'

                bat '''
                if not exist deploy mkdir deploy
                copy HelloWorld.class deploy\\
                '''

                echo 'Deployment Successful'
            }
        }
    }

    post {
        success {
            echo 'Pipeline Executed Successfully'
        }

        failure {
            echo 'Pipeline Failed'
        }

        ##RESULT
        Started by user

[Pipeline] Start of Pipeline

[Pipeline] stage (Build)
Starting Java Build
Build Successful

[Pipeline] stage (Test)
Testing Java Application
Welcome to Jenkins Pipeline
Build, Test and Deploy Completed
Test Successful

[Pipeline] stage (Deploy)
Deploying Application
Deployment Successful

Pipeline Executed Successfully

[Pipeline] End of Pipeline
Finished: SUCCESS
    }
}
