# Automated Resume CI/CD Pipeline

This project is a fully automated CI/CD pipeline that builds and deploys my resume using Jenkins, GitHub, and Netlify.

## How It Works

1. I write my resume in `resume.md` (Markdown format)
2. Push changes to GitHub
3. GitHub webhook triggers Jenkins
4. Jenkins converts Markdown to PDF using Pandoc
5. Jenkins deploys PDF to Netlify
6. Email notification sent on success/failure

## Technologies Used

| Tool | Purpose |
|------|---------|
| Jenkins | CI/CD automation |
| GitHub | Source control and webhooks |
| ngrok | Public tunnel to local Jenkins |
| Pandoc | Markdown to PDF conversion |
| Netlify | Live hosting |
| Gmail SMTP | Email notifications |
| Linux | Operating system |

## Live Resume

View my latest resume here:
[https://eloquent-pony-cf62a4.netlify.app/resume.pdf](https://eloquent-pony-cf62a4.netlify.app/resume.pdf)

## Project Structure

## Pipeline Stages

1. Checkout Code - Pulls latest from GitHub
2. Build PDF - Converts Markdown to PDF
3. Archive PDF - Saves artifact in Jenkins
4. Deploy to Netlify - Uploads to live URL
5. Send Notification - Email on success/failure

## Notifications

- Success: Email with download link
- Failure: Email with error details

## What I Learned

- Building CI/CD pipelines from scratch
- Configuring webhooks between GitHub and Jenkins
- Using ngrok for local Jenkins tunneling
- Automating deployments to Netlify
- Setting up email notifications in Jenkins
- Troubleshooting real-world DevOps issues

## Future Improvements

- Slack notifications
- Multiple resume versions (Technical, Manager)
- DORA metrics dashboard
- Automatic spell check

---

Built with ❤️ by Preshita Jadhav
