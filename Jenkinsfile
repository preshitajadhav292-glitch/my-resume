pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                echo '📥 Pulling the latest resume from GitHub...'
                checkout scm
            }
        }
        
        stage('Build PDF') {
            steps {
                echo '📄 Converting resume.md to PDF...'
                sh 'pandoc resume.md -o resume.pdf -V geometry:margin=1in'
            }
        }
        
        stage('Archive PDF') {
            steps {
                echo '💾 Saving the PDF file...'
                archiveArtifacts artifacts: '*.pdf'
            }
        }
        
        stage('Completion') {
            steps {
                echo '✅ Your resume PDF is ready!'
                echo '📁 Check the artifacts section of this build.'
            }
        }
    }
    
    post {
        always {
            echo '🏁 Pipeline execution completed.'
        }
    }
}
