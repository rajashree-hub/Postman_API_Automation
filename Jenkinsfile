pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out API automation project'
            }
        }

        stage('Install Newman') {
            steps {
                bat 'npm install -g newman'
            }
        }

        stage('Run API Tests') {
            steps {
                bat 'npx --yes newman run "Create User.postman_collection.json"'
            }
        }
    }
}
