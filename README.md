# Auto-scaling-groups


---

## ✅ What is Auto Scaling in AWS?

**AWS Auto Scaling** automatically adjusts the number of EC2 instances to handle your application load — scaling **out** during high demand and **in** when demand decreases.

---

## 🔧 Key Components of Auto Scaling

| Component                    | Description                                                      |
| ---------------------------- | ---------------------------------------------------------------- |
| **Launch Template**          | Defines instance settings (AMI, type, key pair, security groups) |
| **Auto Scaling Group (ASG)** | A group of EC2 instances managed by scaling policies             |
| **Scaling Policy**           | Rules that control when to add or remove EC2 instances           |
| **Target Group**             | Used with Load Balancer to distribute traffic to instances       |
| **Load Balancer (ALB/ELB)**  | Automatically routes traffic to healthy instances                |
| **CloudWatch**               | Monitors metrics and triggers scaling actions                    |

---

## ⚙️ Auto Scaling Workflow (Step-by-Step)

1. **Create Launch Template**

   * Go to EC2 → Launch Templates → Create launch template
   * Choose AMI, instance type, key pair, security groups, etc.

2. **Create Target Group**

   * Go to EC2 → Load Balancers → Target Groups
   * Select target type: Instance
   * Protocol: HTTP, Port: 80

3. **Create Load Balancer (ALB)**

   * Choose Application Load Balancer
   * Add listener (HTTP:80)
   * Register the **Target Group**

4. **Create Auto Scaling Group**

   * Go to EC2 → Auto Scaling Groups → Create
   * Attach your launch template
   * Choose number of instances (min, desired, max)
   * Attach Load Balancer (optional but recommended)
   * Select VPC and subnets (2+ for high availability)

5. **Configure Scaling Policies**

   * Use **Target Tracking Policy** (recommended)
   * Example: Keep average CPU utilization at 60%
   * Auto Scaling will adjust instance count automatically

---

## ✅ Types of Scaling

| Type                   | Description                                         |
| ---------------------- | --------------------------------------------------- |
| **Dynamic Scaling**    | Responds to real-time changes (e.g., CPU > 70%)     |
| **Scheduled Scaling**  | Based on known patterns (e.g., scale at 9AM daily)  |
| **Predictive Scaling** | Uses machine learning to forecast demand (advanced) |

---

## 📈 Common CloudWatch Metrics to Trigger Scaling

* **CPUUtilization**
* **NetworkIn / NetworkOut**
* **RequestCountPerTarget (ALB)**
* **Custom Metrics** (you can define your own)

---

## 📦 Real-World Example

* You have a shopping website
* At night: 1 instance is enough (low traffic)
* In the day: traffic increases → Auto Scaling adds 3 more instances
* At midnight: traffic drops → Auto Scaling removes 3 instances

💸 Saves cost + handles load efficiently.

---

## ✅ Benefits of Auto Scaling

* 📈 **Handles load automatically**
* 💸 **Cost-optimized** (runs only needed instances)
* 🔄 **Fault-tolerant** (replaces failed instances)
* ⏱️ **Always available** (maintains desired capacity)
* 🔐 **Works with Load Balancer** to improve performance

---


## 💬 Interview Tip

> **Q: Why use Auto Scaling in AWS?**
> A: To ensure high availability and cost-efficiency by automatically adjusting EC2 instances based on real-time demand using CloudWatch metrics and scaling policies.

---

Let me know if you want this exported to a **`.md` or `.pdf` file** for your repo, or if you want a **complete working example with EC2 + ALB + ASG + health checks**.

