@Library('shared-lib') _
pipeline {
    agent any
    environment {
        IMAGE_NAME = "YOUR_DOCKERHUB_USERNAME/auth-service"
    }
    stages {
        stage("Checkout") { steps { checkout scm } }
        stage("Build") { steps { buildApp() } }
        stage("Test") { steps { testApp() } }
        stage("Docker Build & Push") { steps { dockerBuild(IMAGE_NAME) } }
        stage("Deploy") { steps { deployApp("auth-service") } }
    }
}
