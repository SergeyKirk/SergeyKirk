### Hi, I'm Sergey

Senior SRE / Platform engineer, 6 years on AWS, GCP and Kubernetes. Based in Yerevan.

Right now I run the platform for a fintech: 200+ microservices on 11 EKS clusters (~1,000 nodes), all in Terraform and ArgoCD. Most of my time goes to reliability (SLOs, on-call, incident response), cost (Karpenter spot + KEDA scale-to-zero, more than 50% cheaper), per-PR preview environments, and AI agents that review Terraform plans and triage incidents.

Before that: GCP consulting at SADA (GKE from scratch, a 400+ VM AWS to GCP migration) and DevOps at EPAM.

**Repos worth a look**
- [ai-terraform-atlantis](https://github.com/SergeyKirk/ai-terraform-atlantis): Atlantis + Claude on Bedrock, risk review for every Terraform plan
- [ai-terraform-drift-detector](https://github.com/SergeyKirk/ai-terraform-drift-detector): scheduled drift scans on Argo Workflows with AI summaries in Slack
- [k8s-ci-load-test](https://github.com/SergeyKirk/k8s-ci-load-test): multi-node KIND cluster + load tests on every PR
- [aws-eventbridge-rules-dlq](https://github.com/SergeyKirk/aws-eventbridge-rules-dlq): auto-managed DLQs for EventBridge rules

Kubernetes · Terraform · AWS · GCP · ArgoCD · Prometheus/Grafana · Datadog · Python · Go · Bash

[LinkedIn](https://www.linkedin.com/in/sergey-kirakosyan)
