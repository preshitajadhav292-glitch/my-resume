# 🚀 Automated Resume CI/CD Pipeline

This project is a fully automated CI/CD pipeline that builds and deploys my resume using **Jenkins**, **GitHub**, and **Netlify**.

## 📋 How It Works

1. 📝 I write my resume in `resume.md` (Markdown format)
2. 🔄 Push changes to GitHub
3. ⚡ GitHub webhook triggers Jenkins
4. 📄 Jenkins converts Markdown → PDF using Pandoc
5. 🌐 Jenkins deploys PDF to Netlify
6. 📧 Email notification sent on success/failure

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| **Jenkins** | CI/CD automation |
| **GitHub** | Source control & webhooks |
| **ngrok** | Public tunnel to local Jenkins |
| **Pandoc** | Markdown → PDF conversion |
| **Netlify** | Live hosting |
| **Gmail SMTP** | Email notifications |
| **Linux** | Operating system |

## 🔗 Live Resume

View my latest resume here:
👉 **[Live Resume](https://eloquent-pony-cf62a4.netlify.app/resume.pdf)**

## 📂 Project Structure
