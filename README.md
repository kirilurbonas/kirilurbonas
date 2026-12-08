<div align="center">

# Kiril Urbonas

### DevOps / DevSecOps &amp; Platform Engineer — cloud infrastructure on **AWS &amp; Azure**, with **security built in** and **AI tooling** on top

`AWS` · `Azure` · `Kubernetes` · `Terraform` · `GitHub Actions` · `DevSecOps` · `Python` · `LLMs`

<a href="https://www.linkedin.com/in/kiril-urbonas-22089017a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:kiril.u@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.devopsness.com"><img src="https://img.shields.io/badge/Blog-devopsness.com-1f6feb?style=for-the-badge&logo=hashnode&logoColor=white" alt="Blog"></a>
<a href="https://kirilurbonas.com"><img src="https://img.shields.io/badge/Portfolio-kirilurbonas.com-24292f?style=for-the-badge&logo=About.me&logoColor=white" alt="Portfolio"></a>
<img src="https://img.shields.io/badge/📍_Tel_Aviv-Israel-555?style=for-the-badge" alt="Location">

</div>

---

I've spent 8+ years running production cloud infrastructure: AWS migrations, EKS platforms, CI/CD and security pipelines, and the observability that keeps them healthy. Most recently I worked hands-on with enterprise customers on DevSecOps and software supply chain security. Now I build tools that make infrastructure safer, cheaper and easier to run, increasingly with LLMs in the loop.

🔭 **Currently building** — reliability and security tooling: backup fire drills that prove you can actually restore ([FireDrill](https://github.com/kirilurbonas/FireDrill)), supply-chain security for open-weights LLMs on Kubernetes ([AegisLLM](https://github.com/kirilurbonas/AegisLLM)), and AI triage that separates real risk from scanner noise ([VulnSift](https://github.com/kirilurbonas/VulnSift)).

### 🔧 Focus areas

- **Cloud &amp; platform** — AWS and Azure, EKS / AKS, reusable Terraform module libraries, GitOps (Argo CD), self-service infrastructure
- **DevSecOps** — SAST / SCA / IaC scanning, secrets management, SBOM and supply-chain security, policy-as-code
- **SRE &amp; cost** — SLOs, observability (Prometheus / Grafana / Datadog), incident reduction, cloud cost optimization
- **AI for operations** — LLM-powered developer and security tooling, RAG pipelines, self-hosted and air-gapped model serving

### 📌 Projects

| Project | What it is | Stack |
|---|---|---|
| [**terraform-aws-blueprint**](https://github.com/kirilurbonas/terraform-aws-blueprint) | Production-grade AWS module library — VPC · EKS · RDS · IAM · KMS · S3 — validated inputs, examples, CI and tfsec gating | Terraform |
| [**pipeline-armor**](https://github.com/kirilurbonas/pipeline-armor) | Reusable DevSecOps GitHub Actions — SAST, container/IaC scanning, secret detection, SBOM, and one unified deploy gate | GitHub Actions · Python |
| [**FireDrill**](https://github.com/kirilurbonas/FireDrill) | Fire drills for your backups — restores real backups into disposable sandboxes, verifies the data, measures RTO/RPO, emits signed audit evidence (SOC 2 / ISO 27001) | Go · PostgreSQL |
| [**AegisLLM**](https://github.com/kirilurbonas/AegisLLM) | Secure LLM supply chain — scan, inventory, sign and verify open-weights models before Kubernetes will run them | Python · Kubernetes · Sigstore |
| [**VulnSift**](https://github.com/kirilurbonas/VulnSift) | AI security triage — Claude scores real-world risk and flags false positives across SARIF / Snyk / Semgrep / Trivy, then generates fix patches and PRs | Python · Claude API · GitHub Actions |
| [**SecretSentinel**](https://github.com/kirilurbonas/SecretSentinel) | Secrets security platform — pre-commit scanning CLI, AES-256-GCM vault, SQS-driven rotation workers, Prometheus metrics, React dashboard | Go · FastAPI · Node.js · PostgreSQL · React |
| [**swift-mcp**](https://github.com/kirilurbonas/swift-mcp) | MCP server that gives AI coding agents native Xcode and iOS Simulator control — build, test, run, screenshot and debug iOS apps from an agent conversation | TypeScript · MCP · Xcode |
| [**RAG-DocQA**](https://github.com/kirilurbonas/RAG-DocQA) | Document Q&amp;A over PDF / DOCX / Markdown — semantic retrieval, streaming answers, every response traced back to its source | FastAPI · ChromaDB · React |

### ✍️ Writing

- [Race conditions in serverless apps: fix them in Postgres](https://www.prisma.io/blog/race-conditions-in-serverless-apps) — guest post on the Prisma blog
- [kubectl Cheat Sheet 2026: 60 Commands by Task](https://www.devopsness.com/blog/kubectl-cheatsheet)
- [Docker Error Troubleshooting: The Complete Guide](https://www.devopsness.com/blog/docker-error-troubleshooting-guide)
- [Best Infrastructure-as-Code Tools in 2026](https://www.devopsness.com/blog/best-iac-tools)
- [AI Gateway Comparison 2026: LiteLLM, nexos.ai, Cloudflare, Kong and More](https://www.devopsness.com/blog/ai-gateway-comparison)

More at **[devopsness.com](https://www.devopsness.com)** — practical DevOps, cloud and AI-infrastructure guides (~10k readers a month).

### 📊 Impact delivered in production

<div align="center">

![Cloud cost](https://img.shields.io/badge/Cloud_cost-30%25_lower-2ea44f?style=for-the-badge)
![Deployment lead time](https://img.shields.io/badge/Deployment_lead_time-30%25_shorter-2088ff?style=for-the-badge)
![MTTR](https://img.shields.io/badge/MTTR-45%25_lower-8250df?style=for-the-badge)
![Recurring incidents](https://img.shields.io/badge/Recurring_incidents-35%25_fewer-d1242f?style=for-the-badge)
![Uptime](https://img.shields.io/badge/Uptime-99.9%25_SLA-e6522c?style=for-the-badge)

</div>

### 🧰 Tech stack

**Cloud &amp; Containers**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=FF9900)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)

**IaC, CI/CD &amp; GitOps**

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**Observability &amp; Security**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aquasecurity&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

**AI**

![Anthropic](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

### 📜 Certifications

**Microsoft AI &amp; ML Engineering** · **IBM DevOps &amp; Software Engineering** · **IBM Full Stack Developer** · **Google IT Support**
