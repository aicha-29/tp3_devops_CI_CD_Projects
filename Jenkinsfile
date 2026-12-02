pipeline {
    agent any
    stages {
        stage('Clonage') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/aicha-29/tp3_devops_CI_CD_Projects'
            }
        }
        stage('Vérification Python') {
            steps {
                bat 'python --version'
                bat 'python -m pip --version'
            }
        }
        stage('Installation des dépendances') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }
        stage('Analyse qualité - Pylint') {
            steps {
                bat 'python -m pylint calculator.py --fail-under=8'
            }
        }
        stage('Tests unitaires') {
            steps {
                bat 'python -m pytest'
            }
        }
    }
    post {
        always { echo 'Pipeline terminé' }
        success { echo 'BUILD SUCCESS' }
        failure { echo 'BUILD FAILED' }
    }
}