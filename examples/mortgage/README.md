# Mortgage Agent Example

This example demonstrates deploying an AI Mortgage Assistant agent built with the [Agent Development Kit (ADK)](https://github.com/GoogleCloudPlatform/cloud-networking-solutions/tree/main/demos/service-extensions-gke-gateway) on Google Kubernetes Engine (GKE) and the Enterprise Application Blueprint.

## Architecture & Features

The Mortgage Agent showcases an enterprise-grade AI architecture combining GKE Autopilot, cryptographic agent identities, and Model Context Protocol (MCP) tool integrations:

* **ADK Mortgage Assistant Agent**: Containerized AI agent workload running on GKE Autopilot with OpenTelemetry instrumentation and Horizontal Pod Autoscaling (HPA).
* **Agent Identity (SPIFFE) & Agent Registry**: Cryptographic pod identity for AI workloads, integrated with Google Cloud IAM and Agent Platform without relying solely on static service accounts.
* **Model Context Protocol (MCP) Microservices**: Backend MCP tools (`legacy-dms`, `corporate-email`, `income-verification`) deployed as serverless container services on Cloud Run.
* **Model Armor**: Security guardrail integration for screening prompts and responses against sensitive data leakage and jailbreak attempts.
* **Secure Delivery Pipeline**: Automated CI/CD using Cloud Build private worker pools, Artifact Registry, Binary Authorization attestations, and Cloud Deploy pipelines inside VPC Service Controls (VPC-SC) perimeters.

## Directory Structure

* **[`standalone-single-project/`](./standalone-single-project/)**: Complete standalone single-project sandbox environment provisioning harness, networking, private GKE Autopilot cluster, Fleet management, Cloud Run MCP services, and CI/CD pipelines.
* **[`6-appsource/`](./6-appsource/)**: Application source code and deployment manifests:
  * [`mortgage-agent/`](./6-appsource/mortgage-agent/): Source code, Dockerfile, Skaffold, and Kubernetes Gateway/Service manifests for the mortgage assistant.
  * [`mcp-cloud-run/`](./6-appsource/mcp-cloud-run/): Source code and Cloud Build triggers for the backend MCP Cloud Run services.

## Getting Started

To deploy the standalone single-project sandbox version of the Mortgage Agent, follow the step-by-step instructions in the [Mortgage Agent Standalone Guide](./standalone-single-project/README.md).
