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



## IAM Roles and Access Management Architecture

The platform is designed to follow the principle of least privilege, separation of responsibilities and secure authentication using temporary AWS credentials.

![IAM Architecture](docs/architecture/IAM-role-architecture.png)

### IAM Roles and Responsibilities

| IAM Role | Responsibility |
|---|---|
| Terraform Deployment Role | Provision and manage AWS infrastructure. |
| Application CI Role | Authenticate to AWS and publish container images to ECR. |
| EKS Cluster Role | Allow the EKS control plane to interact with required AWS services. |
| Worker Node IAM Role | Support worker node operations and container image pulls from ECR. |
| AWS Load Balancer Controller Role | Manage load balancers and target groups. |
| ExternalDNS Role | Manage authorised Route 53 DNS records. |
| VPC CNI Role | Manage Pod networking and IP address allocation. |
| EBS CSI Driver Role | Provision and manage persistent EBS volumes. |
| Cluster Autoscaler Role | Adjust Auto Scaling Group capacity. |
| Backend Application Role | Access required AWS services securely, where needed. |

### Authentication and Authorisation

- GitHub Actions uses OpenID Connect (OIDC) to assume IAM 
  roles and obtain temporary AWS credentials.
- EKS Pod Identity associates Kubernetes service accounts
  with dedicated IAM roles.
- IAM trust policies restrict which identities can assume roles.
- IAM permission policies restrict allowed actions and resources.

### Security Design Decisions

- Eliminate the need for long-lived AWS access keys in pipelines.
- Apply least-privilege IAM policies.
- Separate infrastructure and application pipeline permissions.
- Separate IAM roles for different deployment environments.
- Isolate workload permissions from worker node permissions.
- Manage IAM roles, policies and trust relationships using Terraform.
- Maintain auditability through AWS CloudTrail.

This diagram represents the proposed IAM architecture.
IAM roles and permissions will be implemented and
validated during infrastructure provisioning.




