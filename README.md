# KubeSentinel
AI-Assisted Kubernetes Incident Response System 
KubeSentinel monitors applications running on Kubernetes and detects failures such as crashing containers or a wrong image version. It collects the logs and events, uses AI to explain the likely cause and suggests a fix. The fix runs only after a user approves it, then the system checks that the application has recovered and saves the incident history.

Technologies Used:

Frontend: React.js, Vite, Tailwind CSS
Backend: Python, FastAPI
Database: PostgreSQL, SQLAlchemy
Containers and orchestration: Docker, Kubernetes (k3d)
AI: LLM API
CI and version control: Jenkins, Git, GitHub
Monitoring: Prometheus, Grafana
Cloud: AWS EC2, K3s, Terraform
