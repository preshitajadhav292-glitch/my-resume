pipeline {
    agent any

    environment {
        // Add this environment variable
        NETLIFY_AUTH_TOKEN = credentials('netlify-token')
        // You'll add the Site ID below
    }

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
        
        // NEW: Deploy to Netlify
        stage('Deploy to Netlify') {
            steps {
                echo '🌐 Deploying resume to Netlify...'
                // Install Netlify CLI locally
                sh 'npm install netlify-cli@20.1.1'
                
                // Deploy with your Site ID
                sh '''
                    npx netlify deploy \
                        --prod \
                        --dir=./ \
                        --auth=${NETLIFY_AUTH_TOKEN} \
                        --site=YOUR_SITE_ID_HERE
                '''
            }
        }
        
        stage('Completion') {
            steps {
                echo '✅ Your resume PDF is ready and deployed!'
                echo '📁 Check the artifacts section of this build.'
            }
        }
    }
    
    post {
        success {
            echo '🎉 Build succeeded! Sending success email...'
            emailext(
                subject: "✅ Jenkins Build SUCCESS: Resume Deployed!",
                body: """
                    Hello Preshita,
                    
                    Your resume has been successfully built and deployed!
                    
                    📄 Build Number: ${env.BUILD_NUMBER}
                    🕐 Time: ${env.BUILD_TIMESTAMP}
                    🔗 Download: ${env.BUILD_URL}artifact/resume.pdf
                    🌐 Live: https://YOUR-SITE-ID.netlify.app/resume.pdf
                """,
                to: 'preshitajadhav292@gmail.com'
            )
        }
        failure {
            echo '❌ Build failed!'
            emailext(
                subject: "❌ Jenkins Build FAILED",
                body: "Build #${env.BUILD_NUMBER} failed. Check logs: ${env.BUILD_URL}",
                to: 'preshitajadhav292@gmail.com'
            )
        }
        always {
            echo '🏁 Pipeline execution completed.'
        }
    }
}
