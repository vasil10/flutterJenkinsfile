
pipeline {
    agent any

    environment {
        FLUTTER_HOME = '/opt/flutter'
        ANDROID_HOME = '/opt/android-sdk'
        PATH = "/opt/flutter/bin:/opt/android-sdk/platform-tools:/opt/android-sdk/cmdline-tools/latest/bin:${env.PATH}"
    }

    stages {

        stage('Flutter Setup Check') {
            steps {
                sh '''
                    echo "Checking Flutter installation"
                    /opt/flutter/bin/flutter --version

                    echo "Checking Dart installation"
                    /opt/flutter/bin/dart --version

                    echo "Checking Android SDK"
                    ls -la /opt/android-sdk
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '/opt/flutter/bin/flutter pub get'
            }
        }

        stage('Code Analysis') {
            steps {
                sh '/opt/flutter/bin/flutter analyze'
            }
        }

        stage('Unit Tests') {
            steps {
                sh '/opt/flutter/bin/flutter test'
            }
        }

        stage('Build APK') {
            steps {
                sh '/opt/flutter/bin/flutter build apk --release'
            }
        }

        stage('Build App Bundle') {
            steps {
                sh '/opt/flutter/bin/flutter build appbundle --release'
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
            echo 'Flutter build completed successfully!'
        }

        failure {
            echo 'Flutter build failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
