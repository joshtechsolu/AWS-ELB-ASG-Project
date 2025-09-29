# AWS-ELB-ASG-Project
AWS ELB &amp; ASG Project

1. Application Load Balancer (ALB)

Works at Layer 7 (Application Layer) of the OSI model.

Can route traffic based on content, such as URLs, headers, cookies, or paths.

Supports features like sticky sessions, WebSockets, and SSL termination.

✅ Use Case: Hosting multiple applications on the same domain (e.g., /api goes to microservices, /app goes to a web frontend).

2. Network Load Balancer (NLB)

Works at Layer 4 (Transport Layer).

Handles millions of requests per second with very low latency.

Routes traffic purely based on IP protocol data (TCP, UDP, TLS).

✅ Use Case: A financial trading app that needs ultra-fast TCP connections with minimal delay.

3. Gateway Load Balancer (GLB)

Works at Layer 3 (Network Layer).

Designed to deploy, scale, and manage third-party virtual appliances (e.g., firewalls, intrusion detection, deep packet inspection).






-AWS Load Balancing and Auto Scaling Assignment
 Load Balancer Types

AWS offers three main types of Elastic Load Balancers (ELBs):

Application Load Balancer (ALB):
Operates at the Application Layer (Layer 7). It can route requests based on content such as path (/app vs /api), headers, or hostnames. This makes it ideal for microservices or applications running multiple routes.

Example Use Case: Hosting multiple services on the same domain, where /api is routed to the backend API and /frontend goes to a web app.

Network Load Balancer (NLB):
Works at the Transport Layer (Layer 4). It is built for ultra-fast, high-throughput traffic and can handle millions of requests per second. It is protocol-aware (TCP/UDP) but does not look at HTTP content.

Example Use Case: A low-latency stock trading app that requires high performance TCP connections.

Gateway Load Balancer (GLB):
Functions at the Network Layer (Layer 3). It is used mainly to deploy third-party virtual appliances such as firewalls or intrusion detection systems. Traffic is routed transparently through these appliances.

Example Use Case: Deploying a firewall appliance to inspect and filter inbound traffic before it reaches internal applications.

Steps to Configure ALB and ASG

Launched EC2 Instances

Created two Ubuntu t3.micro instances in different Availability Zones.because assignment required us to create with t2.micro,but my free tier onlu enable t3.micro

Installed Apache/Nginx and customized index pages:

Server A → "Hello from Server A"

Server B → "Hello from Server B"

Created Application Load Balancer (ALB)

Selected at least 2 Availability Zones.

Created a Target Group and registered both EC2 instances.

Tested by visiting the ALB DNS name and confirmed traffic alternated between Server A and Server B.

Configured Launch Template & Auto Scaling Group (ASG)

Created a Launch Template allowing SSH (22) and HTTP (80).

Defined Auto Scaling Group:

Minimum = 1

Desired = 1

Maximum = 3

Attached ASG to the ALB Target Group.

Tested Scaling

Terminated one instance manually.

Verified that a new instance was automatically launched by the ASG.

Confirmed that extra instances were terminated when not needed.

Shared Responsibility Model

The AWS Shared Responsibility Model ensures that AWS and customers share security and management tasks:

What AWS Secures:
AWS is responsible for securing the infrastructure that runs cloud services, including hardware, networking, physical data centers, and managed services (like ALB, ASG, and EC2 hypervisors).

What the Customer Secures:
The customer is responsible for securing their own workloads. This includes the operating system, application patches, user access (IAM), firewall/security group rules, and data stored on EC2 or EBS.

In short, AWS handles the cloud itself, while the customer secures what they put in the cloud.

Routes traffic to these appliances transparently.

✅ Use Case: An enterprise deploying a network firewall appliance to inspect and filter all traffic before it reaches private applications.
