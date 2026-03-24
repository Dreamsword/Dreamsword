# Hey, I'm Hein

Senior Cloud & DevOps Engineer based in Cape Town, South Africa. I build and maintain cloud infrastructure, CI/CD pipelines, and developer tooling — mostly on AWS with Kubernetes.

I've been working with Linux since 2008 and cloud infrastructure since the early days of Azure, now primarily focused on AWS and Kubernetes. I care about automation, reliability, and making developers' lives easier.

## What I Work With

**Cloud & Infrastructure:** AWS (EKS, ECR, RDS, S3, Lambda, CloudFront, ElastiCache, IAM, SSO), Terraform, CloudFormation

**Containers & Orchestration:** Kubernetes, EKS, Docker, ArgoCD, Karpenter, Helm

**CI/CD & Automation:** GitHub Actions, AWS CodeBuild, CodePipeline, Renovate

**Monitoring & Observability:** Grafana, VictoriaMetrics, Loki, CloudWatch, Alertmanager

**Languages & Scripting:** Bash, Python, YAML (yes, it counts when you write enough of it)

**Other:** PostgreSQL, MySQL, Linux administration, Ansible, Jenkins, Git

## Portfolio Projects

These are genericized, open-source versions of production systems I've built and operated:

### [PR Automation Suite](https://github.com/Dreamsword/pr-automation-suite)
Reusable GitHub Actions workflows for automated PR reviewer assignment (load-aware round-robin), Slack DM notifications, template validation, and CI failure alerts. Designed for teams that want fair review distribution without third-party apps.

### [CodeBuild GitOps Pipeline](https://github.com/Dreamsword/codebuild-gitops-pipeline)
End-to-end CI/CD: AWS CodeBuild webhook builds, multi-account ECR push via cross-account roles, and automated GitOps deployments via ArgoCD. Config-driven Dockerfile selection, retry logic for transient GitHub failures, and automated production PRs.

### [Terraform Multi-Account Scaffold](https://github.com/Dreamsword/terraform-multi-account-scaffold)
A flat-stack Terraform layout for managing AWS infrastructure across multiple accounts. Includes an interactive Python CLI runner (plan/apply/import/destroy), pre-commit quality gates (fmt, tflint, trivy, credential detection), and SSO permission set patterns. No modules, no workspaces — just explicit, self-contained stacks.

### [Dev Onboard Toolkit](https://github.com/Dreamsword/dev-onboard-toolkit)
CLI tool for developer lifecycle management in application databases. Fetches credentials from AWS Secrets Manager, hashes passwords with bcrypt (auto-managed venv), and executes idempotent SQL for onboarding, offboarding, and role elevation across environments.

## Background

I've worked across ISP/hosting environments, email infrastructure (mail routing, DKIM/DMARC, Exim), and cloud-native platforms. My recent focus has been on migrating CI/CD from GitHub Actions to AWS CodeBuild, Karpenter node management, multi-account AWS architecture, and building developer experience tooling.

I'm currently open to remote opportunities — feel free to reach out.

## Get In Touch

[LinkedIn](https://www.linkedin.com/in/heinreyneke)
