# eks-platform-engineering

## Project Overview

This project demonstrates the design and implementation
of a secure, scalable and highly available AWS EKS
platform using Terraform, GitHub Actions, Kubernetes,
Helm and Argo CD.

## VPC and Subnet Architecture

The infrastructure is designed across three Availability
Zones, with public and private subnets to support
security, availability and fault tolerance.

![VPC Architecture](docs/architecture/vpc-subnet-architecture.png)



## EKS Cluster and Worker Node Architecture

The platform is designed to use Amazon EKS to provide a highly
available, scalable and secure Kubernetes environment for
containerised frontend and backend applications.

![EKS Cluster Architecture](docs/architecture/EKS-cluster-architecture.png)

### Architecture Components

- **EKS Managed Control Plane:** Managed by AWS across multiple
  Availability Zones to provide control plane availability.

- **Managed Node Group:** EC2 worker nodes distributed across
  three Availability Zones within private subnets.

- **Application Workloads:** Frontend and backend applications
  deployed as Kubernetes Pods.

- **Core EKS Add-ons:** Amazon VPC CNI, CoreDNS, kube-proxy,
  EBS CSI Driver and EKS Pod Identity Agent.

- **Platform Capabilities:** Argo CD, Cluster Autoscaler,
  Metrics Server, AWS Load Balancer Controller, ExternalDNS,
  CertManager, Prometheus and Grafana.

### Design Decisions

- Multi-AZ architecture to improve availability and fault tolerance.
- Private subnets to reduce direct internet exposure of worker nodes.
- Managed node groups to simplify worker node lifecycle management.
- Automated scaling to accommodate changing workload demands.
- GitOps to enable consistent and auditable deployments.
- Centralised monitoring to provide operational visibility.

The diagram represents the target architecture. Components
will be provisioned and validated during implementation.