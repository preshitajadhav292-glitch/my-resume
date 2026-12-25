# Resume CI/CD Pipeline (Jenkins → Netlify)

My resume lives in this repo as Markdown. Every `git push` triggers a Jenkins pipeline that turns it into a PDF with Pandoc, archives it, deploys it to Netlify and emails me the result.

**Live resume:** https://eloquent-pony-cf62a4.netlify.app/resume.pdf

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Pandoc](https://img.shields.io/badge/Pandoc-555?style=flat-square)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)
![ngrok](https://img.shields.io/badge/ngrok-1F1E37?style=flat-square&logo=ngrok&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## How it works

```
git push ──▶ GitHub webhook ──▶ ngrok tunnel ──▶ Jenkins (local)
                                                   │
   Checkout ──▶ Build PDF (Pandoc) ──▶ Archive artifact ──▶ Deploy (Netlify CLI)
                                                   │
                                     Email on success or failure
```

| Stage | What happens |
|---|---|
| Checkout Code | Jenkins pulls the latest commit from GitHub |
| Build PDF | `pandoc resume.md -o resume.pdf` with 1-inch margins |
| Archive PDF | The PDF is saved as a Jenkins build artifact |
| Deploy to Netlify | Netlify CLI deploys the PDF to the live site |
| Post actions | Email with the build number and download link on success, or the log link on failure |

## Project structure

```
my-resume/
├── Jenkinsfile   # Declarative pipeline: 4 stages + email notifications
├── resume.md     # The resume itself, written in Markdown
└── README.md
```

## Secrets

The Netlify token is stored in Jenkins Credentials (`netlify-token`) and read with `credentials()`, so it never appears in the repo or the build log.

## What I learned

- Writing a declarative Jenkinsfile with stages and post actions
- Connecting GitHub webhooks to a local Jenkins through ngrok
- Keeping deploy tokens in Jenkins Credentials instead of in code
- Deploying static files to Netlify from the CLI
- Setting up email notifications with the Email Extension plugin
- Debugging a real pipeline step by step (the commit history shows each fix)

## Next steps

- [ ] Move the same pipeline to GitHub Actions so it runs without my laptop
- [ ] Add a spell-check stage
- [ ] Add Slack notifications
