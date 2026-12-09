
pipeline {
    agent any

    environment {
        FLUTTER_HOME = '/opt/flutter'
        ANDROID_HOME = '/opt/android-sdk'
        PATH = "${FLUTTER_HOME}/bin:${ANDROID_HOME}/cmdline-tools/latest/bin:${ANDROID_HOME}/platform-tools:${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Flutter source code...'
                checkout scm
            }
        }

        stage('Flutter Version') {
            steps {
                sh 'flutter --version'
                sh 'dart --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Flutter dependencies...'
                sh 'flutter pub get'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Running Flutter analysis...'
                sh 'flutter analyze'
            }
        }

        stage('Unit Tests') {
            steps {
                echo 'Running Flutter tests...'
                sh 'flutter test'
            }
        }

        stage('Build APK') {
            steps {
                echo 'Building Android APK...'
                sh 'flutter build apk --release'
            }
        }

        stage('Build App Bundle') {
            steps {
                echo 'Building Android App Bundle...'
                sh 'flutter build appbundle --release'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'build/app/outputs/flutter-apk/*.apk',
                                 fingerprint: true

                archiveArtifacts artifacts: 'build/app/outputs/bundle/release/*.aab',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Flutter application build completed successfully!'
        }

        failure {
            echo 'Flutter application build failed!'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
