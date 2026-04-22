pipeline {
    agent any
    
    tools {
        // NOTE: This 'maven' name must match the name you give 
        // to Maven in your Jenkins Global Tool Configuration
        maven 'maven' 
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        
        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
