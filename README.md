\# DevOps Nodejs Demo Project 🚀



!\[CI](https://github.com/rvl-vijaya/devops-nodejs-demo/actions/workflows/ci.yml/badge.svg)



A \*\*containerized Node.js app\*\* demonstrating DevOps best practices: Docker + GitHub Actions CI.



\---



\## 🛠 Technologies



\- Node.js

\- Docker \& Docker Compose

\- GitHub Actions (CI)

\- Git



\---



\## 📂 Project Structure



devops-nodejs-demo/

│

├── app/

│ └── app.js

├── Dockerfile

├── package.json

└── .github/workflows/ci.yml





\---



\## ⚡ How to Run



```powershell

\# Build Docker image

docker build -t devops-nodejs-demo .



\# Run container

docker run -p 3000:3000 devops-nodejs-demo



\# Open in browser

http://localhost:3000

