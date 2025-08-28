# WordPress Site on AWS for DigitalBoost
## **Overview**

DigitalBoost, a medium-sized digital marketing agency, wants a **scalable, secure, and cost-efficient WordPress solution** that will grow with their client base and traffic needs. As an AWS Solution Architect, the solution leverages **AWS-managed services** (VPC, RDS, EFS, ALB, Auto Scaling) to build a high-performance deployment.

The architecture ensures:

* **High availability** via load balancing and multi-AZ deployments.
* **Scalability** through Auto Scaling Groups (ASG).
* **Security** with VPC isolation, security groups, encryption, and restricted access.
* **Cost optimization** using managed services and pay-as-you-go scaling.

---

## **Pre-requisites**

* **TechOps Essentials**: Networking, IAM roles, Linux basics, web servers (Apache/Nginx), WordPress setup.
* **AWS Fundamentals**: EC2, RDS, S3/EFS, VPC, ALB, IAM.
* AWS Account with sufficient service quotas.

---

## **Deliverables**

1. **Documentation** – Step-by-step component setup + security implementation.
2. **Demonstration** – Live running WordPress site, showing Auto Scaling under simulated load.

---

# **Implementation Guide**

---

### **1. VPC Setup**

**Objective:** Create an isolated and secure networking environment for WordPress infrastructure.

**Steps:**

1. In AWS Console → VPC → Create VPC.

   * CIDR block: `10.0.0.0/16`.
2. Create **2 public subnets** (e.g., `10.0.1.0/24`, `10.0.2.0/24`).
3. Create **2 private subnets** (e.g., `10.0.3.0/24`, `10.0.4.0/24`).
4. Create an **Internet Gateway (IGW)** and attach it to the VPC.
5. Create **Route Tables**:

   * Public Subnets → route to IGW.
   * Private Subnets → route via NAT Gateway (configured later).
6. Associate route tables with subnets.

**Security:**

* Only load balancer and NAT Gateway in public subnet.
* EC2 instances and RDS strictly in private subnet.

---

### **2. Public and Private Subnet with NAT Gateway**

**Objective:** Ensure WordPress EC2 instances (in private subnets) can access the internet securely.

**Steps:**

1. Deploy a **NAT Gateway** in public subnet with Elastic IP.
2. Update private subnet route tables → default route to NAT Gateway.
3. Verify: Instances in private subnet can **pull OS/app updates** but are not directly exposed to the internet.

**Security:**

* NAT only allows outbound traffic.
* No inbound traffic from internet to private subnets.

---

### **3. AWS MySQL RDS Setup**

**Objective:** Use Amazon RDS to store WordPress database securely and reliably.


**Steps:**

1. Navigate → RDS → Create Database.

   * Engine: **MySQL**.
   * Deployment: **Multi-AZ for HA**.
   * Instance class: `db.t3.medium` (scalable later).
2. Place RDS in **private subnets** (via DB subnet group).
3. Disable **public accessibility**.
4. Configure **parameter group** for WordPress (e.g., `max_connections`).
5. Create **RDS Security Group**:

   * Inbound: Allow MySQL (3306) only from EC2 Security Group (not public).
6. Store DB credentials securely in **AWS Secrets Manager**.

**Security:**

* Encrypt storage (KMS).
* Automated backups and snapshots enabled.
* IAM authentication optionally for enhanced security.

---

### **4. EFS Setup for WordPress Files**

**Objective:** Store WordPress content (themes, plugins, media uploads) in a **shared file system** accessible by all EC2 instances.

**Steps:**

1. Create **Amazon EFS** in same VPC.
2. Configure **mount targets** in all private subnets.
3. On EC2 instances, install:

   ```bash
   sudo yum install -y amazon-efs-utils
   sudo mkdir -p /var/www/html
   sudo mount -t efs fs-123456:/ /var/www/html
   ```
4. Update **/etc/fstab** to persist mount.
5. Deploy WordPress files on EFS.

**Security:**

* Restrict EFS access to only WordPress EC2 SG.
* Encrypt at rest (KMS) and in transit (TLS).

---

### **5. Application Load Balancer (ALB)**

**Objective:** Distribute traffic across WordPress EC2 instances for HA and load distribution.

**Steps:**

1. Create **ALB** in public subnets.
2. Configure **Listeners**:

   * Port 80 (HTTP).
   * Port 443 (HTTPS) with SSL from ACM.
3. Create **Target Group** → Register EC2 instances (WordPress in private subnets).
4. Enable **health checks** (`/healthcheck.php` or `/index.php`).
5. Point domain (e.g., digitalboost.com) via Route 53 → ALB DNS.

**Security:**

* Redirect HTTP → HTTPS.
* Attach WAF to protect against SQL injection, XSS, bots.

---

### **6. Auto Scaling Group (ASG)**

**Objective:** Dynamically scale WordPress EC2 instances based on demand.

**Steps:**

1. Create **Launch Template**:

   * Base AMI (Amazon Linux 2 / Ubuntu).
   * Install Apache/PHP/WordPress.
   * Configure EFS mount + RDS DB connection.
   * Assign IAM Role (for S3/EFS access if needed).
2. Create **ASG**:

   * Subnets: Private ones.
   * Attach to ALB Target Group.
   * Min size: 2, Max size: 6.
3. Define **Scaling Policies**:

   * Scale out: CPU > 70% for 5 mins.
   * Scale in: CPU < 30% for 10 mins.

**Security:**

* Instances in private subnets (SSH only via Bastion host).
* Use **SSM Session Manager** instead of direct SSH if possible.

---

# **Monitoring & Maintenance**

* **CloudWatch Alarms** for CPU, memory, latency.
* **CloudTrail** for auditing API calls.
* **VPC Flow Logs** for network monitoring.
* **Backup Strategy**:

  * Daily RDS snapshot.
  * EFS backup to S3 via AWS Backup.

---

# **Demonstration Steps**

1. Access WordPress via **ALB DNS/Domain**.
2. Perform **load test** (Apache JMeter, Locust).
3. Show **CloudWatch metrics** triggering ASG to launch new instances.
4. Verify traffic distribution in **ALB target group**.

---

# **Conclusion**

This architecture ensures **DigitalBoost’s WordPress platform** is:

* **Scalable** → Auto Scaling adjusts EC2 count on demand.
* **Highly available** → ALB + Multi-AZ RDS + EFS.
* **Secure** → VPC isolation, SG rules, IAM roles, encryption.
* **Cost-effective** → Pay-per-use scaling + managed services.