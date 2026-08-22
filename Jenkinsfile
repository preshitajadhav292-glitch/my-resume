pipeline {
    agent any

    environment {
        NETLIFY_AUTH_TOKEN = credentials('netlify-token')
        NETLIFY_SITE_ID = '83e2f05d-19d8-439d-8514-5df741a3653f'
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
        
        stage('Deploy to Netlify') {
            steps {
                echo '🌐 Deploying resume to Netlify...'
                sh '''
                    # Install Netlify CLI locally
                    npm install netlify-cli@17.0.0
                    
                    # Deploy using local installation
                    npx netlify deploy \
                        --prod \
                        --dir=./ \
                        --auth=${NETLIFY_AUTH_TOKEN} \
                        --site=${NETLIFY_SITE_ID}
                '''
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
                    🌐 Live: https://eloquent-pony-cf62a4.netlify.app/resume.pdf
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
