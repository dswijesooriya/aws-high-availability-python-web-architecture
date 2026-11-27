# Highly Available AWS Infrastructure for Python Web Application

## Overview

This project demonstrates the design and deployment of a highly available cloud infrastructure on Amazon Web Services (AWS) for hosting a simple Python web application.

The infrastructure is built inside a custom Amazon VPC and distributed across two Availability Zones to improve availability and fault tolerance. Application servers run in private subnets and receive incoming requests through a public Application Load Balancer.

An EC2 Auto Scaling Group manages the application instances, while NAT Gateways provide outbound internet connectivity for resources in private subnets. A Bastion Host is used for administrative access to private EC2 instances.

The main objective of this project is to understand how production-style AWS infrastructure can be designed using networking, security, availability, and scalability principles.

---

## Project Objectives

- Design and configure a custom Amazon VPC.
- Implement a multi-AZ architecture for improved availability.
- Separate public and private resources using subnet segmentation.
- Deploy application servers in private subnets without public IP addresses.
- Configure an Application Load Balancer to distribute incoming traffic.
- Implement EC2 Auto Scaling to maintain and adjust application server capacity.
- Configure Bastion Host access for administration of private instances.
- Implement NAT Gateways for outbound internet connectivity from private subnets.
- Apply security groups following the principle of least privilege.
- Understand incoming, outgoing, and administrative network traffic flows.

---

## Architecture

The infrastructure is deployed across two Availability Zones with separate public and private subnets.

### Architecture Diagram

![AWS Architecture Diagram](diagrams/architecture.jfif)

> 

### Architecture Components

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Provides an isolated cloud network for the project |
| Availability Zones | Improve availability by distributing infrastructure |
| Public Subnets | Host internet-facing resources |
| Private Subnets | Host application servers without direct public access |
| Internet Gateway (IGW) | Provides internet connectivity to the VPC |
| Application Load Balancer (ALB) | Receives and distributes incoming application traffic |
| Target Group | Routes requests to registered, healthy application instances |
| EC2 Instances | Run the Python application |
| Auto Scaling Group (ASG) | Maintains and adjusts EC2 instance capacity |
| Launch Template | Defines the configuration for launched EC2 instances |
| Bastion Host | Provides administrative access to private EC2 instances |
| NAT Gateways | Allow private instances to initiate outbound internet connections |
| Security Groups | Control permitted inbound and outbound network traffic |

---

## Network Design

### VPC Configuration

| Setting | Value |
|---|---|
| VPC CIDR | `10.0.0.0/16` |
| Availability Zones | 2 |
| Public Subnets | 2 |
| Private Subnets | 2 |
| Internet Gateway | 1 |
| NAT Gateways | 2 |

### Subnet Allocation

| Subnet | CIDR Block | Availability Zone | Purpose |
|---|---|---|---|
| Public Subnet A | `10.0.1.0/24` | AZ-A | ALB, Bastion Host, NAT Gateway |
| Public Subnet B | `10.0.2.0/24` | AZ-B | ALB, NAT Gateway |
| Private Subnet A | `10.0.11.0/24` | AZ-A | Application EC2 instances |
| Private Subnet B | `10.0.12.0/24` | AZ-B | Application EC2 instances |

### Network Segmentation

The VPC is divided into public and private subnets to separate internet-facing infrastructure from application servers.

- **Public subnets:** Contain resources that require public connectivity, such as the Application Load Balancer, Bastion Host, and NAT Gateways.
- **Private subnets:** Contain the application EC2 instances, which are not directly accessible from the internet.

This separation reduces direct exposure of application servers and provides better network security.

---

## Traffic Flow

### 1. Incoming Application Traffic

When a user accesses the Python application, the request follows this path:

![Incoming Traffic Flow](diagrams/traffic-flow.jfif)

```text
Internet User
     |
     v
Internet Gateway
     |
     v
Application Load Balancer
     |
     v
Target Group
     |
     +-----------------------+
     |                       |
     v                       v
Private EC2 - AZ A       Private EC2 - AZ B
     |                       |
     v                       v
Python Application       Python Application
     |
     v
Response returned to the user
```

**Traffic process:**

1. A user sends an HTTP/HTTPS request to the ALB DNS endpoint.
2. The request reaches the VPC through the Internet Gateway.
3. The Application Load Balancer receives the request.
4. The ALB forwards the request to a healthy target in the Target Group.
5. The selected private EC2 instance processes the request using the Python application.
6. The response is returned through the load balancer to the user.

Application servers are not directly exposed to internet users.

---

### 2. Administrative Access Through Bastion Host

The Bastion Host acts as a jump server for securely accessing application servers located in private subnets.
![BastionHost](diagrams/bastinhost-Accessing.jfif)

```text
Administrator's Computer
        |
        | SSH
        v
Bastion Host
(Public Subnet)
        |
        | SSH via private IP
        v
Private EC2 Instance
```

**Traffic process:**

1. The administrator connects to the Bastion Host.
2. The Bastion Host is used as the entry point for administrative access.
3. From the Bastion Host, the administrator connects to private EC2 instances using their private IP addresses.
4. Application servers can be managed without exposing SSH directly to the internet.

---

### 3. Outbound Internet Traffic From Private EC2

Private application servers require internet connectivity for tasks such as downloading packages, installing updates, and accessing external services.

```text
Private EC2 - AZ A
        |
        v
Private Route Table A
        |
        v
NAT Gateway A
(Public Subnet A)
        |
        v
Internet Gateway
        |
        v
Internet / External Services
```

The second Availability Zone has its own outbound path:

```text
Private EC2 - AZ B
        |
        v
Private Route Table B
        |
        v
NAT Gateway B
(Public Subnet B)
        |
        v
Internet Gateway
        |
        v
Internet / External Services
```

NAT Gateways allow private EC2 instances to initiate outbound connections to the internet without allowing unsolicited inbound internet connections directly to those instances.

---

## Route Table Design

### Public Route Table

| Destination | Target |
|---|---|
| VPC CIDR `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Internet Gateway |

The public subnets use the Internet Gateway for internet routing.

### Private Route Table - AZ A

| Destination | Target |
|---|---|
| VPC CIDR `10.0.0.0/16` | Local |
| `0.0.0.0/0` | NAT Gateway A |

### Private Route Table - AZ B

| Destination | Target |
|---|---|
| VPC CIDR `10.0.0.0/16` | Local |
| `0.0.0.0/0` | NAT Gateway B |

Each private subnet uses its NAT Gateway in the same Availability Zone for outbound internet access.

---

## Security Design

Security Groups are used to control communication between different infrastructure components.

### ALB Security Group

- Allow HTTP traffic on port 80 from the internet.
- Allow HTTPS traffic on port 443 from the internet when HTTPS is configured.
- Allow application traffic outbound to the application server security group.

### Bastion Host Security Group

- Allow SSH access only from an authorized administrator IP address.
- Allow SSH access to private application servers.

### Application Server Security Group

- Allow application traffic only from the ALB security group.
- Allow SSH access only from the Bastion Host security group.
- Allow required outbound connections for application functionality and updates.

### Security Principles

- Application servers are deployed in private subnets.
- Application servers do not require public IP addresses.
- SSH access to application servers is restricted to the Bastion Host.
- The ALB is the entry point for application traffic.
- Security groups are configured to restrict unnecessary access.

---

## High Availability and Resiliency

The architecture uses multiple AWS components to reduce single points of failure.

### Multi-AZ Deployment

Application servers are distributed across two Availability Zones. If an instance or an Availability Zone experiences a failure, the architecture is designed to continue serving traffic through healthy resources in the other Availability Zone, subject to the failure scenario and remaining capacity.

### Application Load Balancer

The ALB performs health checks and distributes requests to healthy application instances.

### Auto Scaling Group

The Auto Scaling Group:

- Maintains the configured desired capacity.
- Replaces unhealthy or terminated instances.
- Distributes instances across Availability Zones.
- Supports scaling based on configured scaling policies.

### Redundant NAT Gateways

Each Availability Zone has its own NAT Gateway to reduce cross-AZ dependency for private subnet outbound internet traffic.

---

## Application Deployment

The application is a simple Python web application deployed on EC2 instances located in private subnets.

Application deployment process:

1. Launch application instances using the Launch Template and Auto Scaling Group.
2. Access the private EC2 instances through the Bastion Host.
3. Install the required Python runtime and dependencies.
4. Deploy and configure the Python application.
5. Start the application service.
6. Configure the Target Group health check.
7. Verify the application through the ALB DNS endpoint.

---

## Resiliency Testing

The following tests can be used to validate the architecture:

| Test | Expected Result |
|---|---|
| Access the application using the ALB DNS name | Application responds successfully |
| Stop or terminate an application EC2 instance | ASG replaces the instance if required by its health and scaling configuration |
| Check ALB target health | Unhealthy instances are not used for routing |
| Access private EC2 through Bastion | Administrative access works without a public IP on app instances |
| Test outbound internet from a private instance | Outbound connection works through its NAT Gateway |
| Verify instances across both AZs | Application capacity is distributed across AZs |
| Test an application instance failure | Healthy targets continue serving requests, assuming sufficient healthy capacity |

---

## Key Learning Outcomes

Through this project, I gained practical experience with:

- AWS VPC design and subnet planning.
- CIDR addressing and IP allocation.
- Public and private subnet architecture.
- Route tables and network routing.
- Internet Gateway and NAT Gateway functionality.
- EC2 deployment and management.
- Application Load Balancer and Target Groups.
- EC2 Auto Scaling and Launch Templates.
- Bastion Host administration.
- Security Groups and network access restrictions.
- Multi-AZ high availability concepts.
- Cloud infrastructure troubleshooting.

---

## Technologies and Services

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- Application Load Balancer (ALB)
- EC2 Auto Scaling
- Launch Templates
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Python

---

## Architecture Summary

This project demonstrates how to deploy a Python web application on AWS using a secure and highly available network architecture.

The infrastructure separates public-facing resources from private application servers, distributes application capacity across two Availability Zones, uses an Application Load Balancer for incoming traffic, an Auto Scaling Group for instance management, a Bastion Host for administrative access, and NAT Gateways for outbound internet connectivity from private subnets.

The design applies cloud networking, security, availability, and scalability concepts commonly used in production cloud environments.

---

## Author

**Dishan Sanjula Wijesooriya**

Undergraduate | Information and Communication Technology  
Interested in Cloud Computing, DevOps, Networking, and Infrastructure Automation

---

## Reference

- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Elastic Load Balancing Documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [EC2 Auto Scaling Documentation](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
