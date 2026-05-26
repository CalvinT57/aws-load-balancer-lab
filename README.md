# ☁️ AWS Application Load Balancer Lab

## 📌 Project Overview

This project demonstrates how to deploy scalable and highly available web infrastructure within AWS using an Application Load Balancer (ALB), EC2 instances, target groups, health checks, and Apache web servers.

The environment was designed to simulate how enterprise cloud environments distribute traffic across multiple backend servers while maintaining availability, redundancy, and fault tolerance.

This lab focused heavily on:
- Cloud infrastructure deployment
- High availability architecture
- Traffic distribution
- Load balancing
- Health check validation
- Cloud troubleshooting
- Operational monitoring concepts

---

# 🏗️ Architecture Overview

The architecture consists of:

- Two Amazon EC2 Linux web servers
- Apache web services running on both servers
- An AWS Application Load Balancer
- A target group containing both EC2 instances
- Health checks validating server availability
- Security groups controlling inbound traffic
- Multiple Availability Zones for redundancy

Traffic flow:

User Request → Application Load Balancer → Target Group → Healthy EC2 Instance → Apache Web Server

---

# ☁️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosted Linux web servers |
| Application Load Balancer | Distributed traffic across backend servers |
| Target Groups | Managed backend EC2 targets |
| Security Groups | Controlled inbound HTTP and SSH traffic |
| Amazon VPC | Provided isolated cloud networking |
| Health Checks | Validated server availability |

---

# 🧠 Technical Concepts Learned

## High Availability
High availability ensures systems remain operational with minimal downtime by distributing workloads across multiple resources and Availability Zones.

## Fault Tolerance
Fault tolerance allows infrastructure to continue functioning even if individual components fail.

## Load Balancing
Load balancing distributes incoming traffic across multiple backend servers to improve scalability, performance, and redundancy.

## Health Checks
Health checks continuously validate whether backend servers are healthy enough to receive traffic.

## Scalability
Scalability allows infrastructure to handle increased workloads efficiently by distributing traffic and expanding resources when needed.

---

# 🔐 Security Concepts Applied

- Security group configuration
- Controlled inbound HTTP traffic
- SSH administrative access
- Availability Zone segmentation
- Health based traffic routing
- Reduced single points of failure

---

# 🛠️ Deployment Process

## Step 1 — Deploy EC2 Web Servers
Two Amazon Linux EC2 instances were launched to function as backend web servers.

## Step 2 — Configure Apache
Apache HTTP services were installed, started, and configured on both servers.

## Step 3 — Create Target Group
A target group was configured to manage backend EC2 targets for the load balancer.

## Step 4 — Configure Application Load Balancer
An internet facing Application Load Balancer was created to distribute incoming HTTP traffic.

## Step 5 — Register Targets
Both EC2 instances were registered within the target group.

## Step 6 — Configure Health Checks
Health checks were configured to monitor server responsiveness and availability.

## Step 7 — Troubleshoot Infrastructure Issues
Several deployment issues were identified and resolved, including:
- Availability Zone mapping problems
- Failed health checks
- Apache service validation
- Security group verification
- Target registration issues

## Step 8 — Validate Traffic Distribution
Traffic routing through the load balancer was successfully validated across both EC2 web servers.

---

# 🚨 Troubleshooting Experience

One of the most valuable aspects of this project was troubleshooting infrastructure issues during deployment.

Issues encountered included:
- Unhealthy targets
- Availability Zone mismatches
- Failed health checks
- Load balancer routing issues
- Apache service configuration problems

Troubleshooting required:
- Reviewing target health
- Verifying subnet mappings
- Confirming Apache services were active
- Checking port 80 accessibility
- Re-registering EC2 targets
- Validating listener rules

This project significantly improved my understanding of operational troubleshooting within cloud environments.

---

# 📸 Project Screenshots

## EC2 Instances Running
![EC2 Instances](screenshots/05-multiple-ec2-instances.png)

---

## Target Group Configuration
![Target Group](screenshots/07-target-group-configured.png)

---

## Load Balancer Network Mapping
![Network Mapping](screenshots/11-load-balancer-network-config.png)

---

## Listener Routing Configuration
![Listener](screenshots/12-listener-routing-config.png)

---

## Healthy Targets
![Healthy Targets](screenshots/14-target-health-healthy.png)

---

## Load Balancer Traffic Distribution
![Traffic Distribution](screenshots/16-load-balancer-distributing-traffic.png)

---

## Routing To Second Web Server
![Second Web Server](screenshots/17-load-balancer-routing-second-server.png)

---

# 🎯 Skills Demonstrated

- AWS cloud infrastructure deployment
- EC2 administration
- Linux server management
- Apache web server configuration
- Application Load Balancer configuration
- Health check troubleshooting
- Network security configuration
- Cloud architecture troubleshooting
- Operational analysis
- High availability concepts
- Fault tolerance implementation
- Traffic distribution validation

---

# 📚 Key Takeaways

This project provided hands on experience with scalable cloud architecture and operational troubleshooting within AWS environments.

The lab reinforced the importance of:
- Redundancy
- Monitoring
- Health validation
- Security configuration
- Traffic distribution
- Infrastructure resilience

This project also helped strengthen my understanding of how enterprise cloud environments maintain application availability and operational continuity.

---

# 👨‍💻 Author

## Calvin Trammell
Cybersecurity Student | AWS Cloud Projects | Security+ Candidate | Cloud and Infrastructure Enthusiast
