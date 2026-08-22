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
        success {
            echo '🎉 Build succeeded! Sending success email...'
            emailext(
                subject: "✅ Jenkins Build SUCCESS: Resume Updated!",
                body: """
                    Hello Preshita,
                    
                    Your resume has been successfully built and archived!
                    
                    📄 Build Number: ${env.BUILD_NUMBER}
                    📁 Job Name: ${env.JOB_NAME}
                    🕐 Time: ${env.BUILD_TIMESTAMP}
                    
                    🔗 Download your resume from Jenkins:
                    ${env.BUILD_URL}artifact/resume.pdf
                    
                    Congratulations on your automated pipeline! 🎉
                    
                    - Jenkins Bot
                """,
                to: 'preshitajadhav292@gmail.com'
            )
        }
        always {
            echo '🏁 Pipeline execution completed.'
        }
    }
}
