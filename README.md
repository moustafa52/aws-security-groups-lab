# AWS Security Groups — Advanced Lab

> **Lab Date:** June 29, 2026  
> **AWS Region:** `us-east-1` (N. Virginia)  
> **Instance Type:** `t3.micro`  
> **OS:** Amazon Linux 2023

---

## 📌 Lab Overview

This lab demonstrates the behavior of **AWS Security Groups** as a **Stateful Firewall**. We explore how **Inbound** and **Outbound** rules control traffic flow to and from an EC2 instance, and how the **Stateful** nature of Security Groups affects established connections versus new requests.

---

## 🏗️ Lab Environment

| Resource | Details |
|----------|---------|
| **Instance Name** | `ec2-for-sg-lab` |
| **Instance ID** | `i-0961f3cbb3722fd26` |
| **Public IPv4 DNS** | `ec2-13-218-37-93.compute-1.amazonaws.com` |
| **Private IP** | `172.31.17.50` |
| **Availability Zone** | `us-east-1c` |
| **Security Group** | `sg-017d67e2ca8be1c68` (default) |
| **VPC** | `vpc-0ca9fcfcb323e78de` |
| **Key Pair** | `test-key.pem` |

---

## 🔐 Security Group Rules (Initial State)

### Inbound Rules
| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| SSH | TCP | 22 | `0.0.0.0/0` | Allow SSH from anywhere |
| All Traffic | All | All | `sg-017d67e2ca8be1c68` (self) | Allow intra-SG communication |

### Outbound Rules
| Type | Protocol | Port Range | Destination | Description |
|------|----------|------------|-------------|-------------|
| All Traffic | All | All | `0.0.0.0/0` | Allow all outbound traffic |

---

## 🧪 Lab Steps & Observations

### Step 1: SSH Connection
Connect to the instance using the key pair:

```bash
ssh -i "test-key.pem" ec2-user@ec2-13-218-37-93.compute-1.amazonaws.com
```

![SSH Connection](images/Screenshot%202026-06-29%20033509.png)

✅ **Result:** Connection successful (Port 22 is open in Inbound Rules).

---

### Step 2: EC2 Instance Details
The instance is running in `us-east-1c` with a public IP assigned.

![EC2 Instance Details](images/Screenshot%202026-06-29%20033531.png)

---

### Step 3: Security Group Attached
The instance uses the default security group.

![Security Group Attached](images/Screenshot%202026-06-29%20033603.png)

---

### Step 4: Inbound Rules (Initial)
Two rules exist: SSH (Port 22) and self-referencing All Traffic.

![Inbound Rules](images/Screenshot%202026-06-29%20033631.png)

---

### Step 5: Outbound Rules (Initial)
Default outbound allows all traffic to anywhere.

![Outbound Rules Initial](images/Screenshot%202026-06-29%20033640.png)

---

### Step 6: Verify Outbound Connectivity
Inside the EC2 instance, test internet connectivity:

```bash
ping google.com
```

![Ping Google Success](images/Screenshot%202026-06-29%20033737.png)

✅ **Result:** Ping works because the default Outbound Rule allows **All Traffic** to `0.0.0.0/0`.

---

### Step 7: Remove All Outbound Rules
Navigate to:
> **EC2 → Security Groups → sg-017d67e2ca8be1c68 → Outbound Rules → Edit outbound rules → Delete all rules → Save**

![Outbound Rules Deleted](images/Screenshot%202026-06-29%20034256.png)

**New Outbound Rules:** `No security group rules found`

---

### Step 8: Test Outbound After Removal
Run again inside the EC2 instance:

```bash
ping google.com
```

![Ping Google Fails](images/Screenshot%202026-06-29%20034322.png)

❌ **Result:** Ping fails. The EC2 cannot initiate **new outbound connections** because there are no Outbound Rules.

> **Key Observation:** The existing SSH session remains active! You can still run commands like `ls`, `pwd`, `whoami`, `date`.

---

### Step 9: Add ICMP Outbound Rule Only
Add a new Outbound Rule:

| Type | Protocol | Port Range | Destination |
|------|----------|------------|-------------|
| All ICMP - IPv4 | ICMP | All | `0.0.0.0/0` |

![ICMP Outbound Added](images/Screenshot%202026-06-29%20034620.png)

---

### Step 10: Test Ping Again (No Inbound ICMP!)
Run inside the EC2 instance:

```bash
ping google.com
```

![Ping Google Success Again](images/Screenshot%202026-06-29%20034631.png)

✅ **Result:** Ping works again!

> **Critical Insight:** There is **NO Inbound ICMP Rule** allowing ping replies to enter the EC2. Yet, the ping replies arrived successfully. This proves that **Security Groups are Stateful**.

---

## 🧠 Key Concepts Demonstrated

### 1. Inbound Rules Control Incoming Traffic
Any packet destined for the EC2 instance must pass through the Inbound Rules first.

```
Laptop / Internet
       ↓
[ Inbound Rules ] ← Filter applied here
       ↓
   EC2 Instance
```

### 2. Outbound Rules Control Outgoing Traffic
Any **new** connection initiated from the EC2 to the outside must pass through Outbound Rules.

```
   EC2 Instance
       ↓
[ Outbound Rules ] ← Filter applied here
       ↓
   Internet / Google
```

### 3. Security Groups are Stateful
Once a connection is allowed (in either direction), all **reply traffic** associated with that connection is automatically permitted — **even if there is no explicit rule for it**.

| Scenario | Outbound Rules | Inbound ICMP Rule | Ping Result | Explanation |
|----------|---------------|-------------------|-------------|-------------|
| Default | All Traffic | None (self only) | ✅ Works | Outbound allowed, replies auto-permitted |
| No Outbound | None | None (self only) | ❌ Fails | Cannot initiate new outbound connection |
| ICMP Outbound only | ICMP only | None | ✅ Works | Request allowed out, reply auto-permitted (Stateful!) |

### 4. Existing vs. New Connections
- **Existing SSH session:** Continues working after deleting Outbound Rules because it was established before the change. The Security Group remembers (stateful) this connection.
- **New Ping request:** Fails without Outbound Rules because it is an **Initial Request** that must match an Outbound Rule.

---

## 📝 Best Practices

1. **Manage Security Groups from the VPC Dashboard** — it shows all SGs in the VPC, not just those attached to a specific instance.
2. **Rename the Default Security Group** — give it a descriptive name like `Default-SG-Production-VPC` instead of just `default`.
3. **Avoid `0.0.0.0/0` in Production** — restrict SSH (Port 22) to your specific IP or a bastion host.
4. **Understand Stateful Behavior** — don't add unnecessary rules for return traffic; AWS handles it automatically.
5. **Least Privilege Principle** — remove the default "All Traffic" Outbound Rule and only allow specific protocols/ports your application needs.

---

## 📊 Lab Summary Table

| Concept | Explanation |
|---------|-------------|
| **Inbound Rules** | Control traffic entering the EC2 instance. |
| **Outbound Rules** | Control traffic leaving the EC2 instance. |
| **Default Security Group** | Allows only resources within the same SG to communicate with each other. |
| **SSH Access** | Requires an Inbound Rule for TCP Port 22. |
| **Ping (ICMP)** | Requires a rule allowing the ICMP protocol. |
| **Deleting Outbound Rules** | Prevents the EC2 from initiating any new external connections. |
| **SSH Persistence** | Continues because Security Groups are Stateful — return traffic is auto-allowed. |
| **Reply Traffic** | Automatically permitted if part of an already-allowed connection. |
| **Initial Request** | Must always match an explicit Inbound or Outbound Rule. |

---

## 🎯 The Most Important Takeaway

> **Security Groups are Stateful.**
>
> - If a connection is initiated and allowed, all related reply traffic is automatically permitted.
> - Any **new** connection (Initial Request) must match an explicit rule in the Security Group, or it will be blocked.

---

## 🔗 Useful AWS CLI Commands

```bash
# Describe the security group
aws ec2 describe-security-groups --group-ids sg-017d67e2ca8be1c68

# Describe the instance
aws ec2 describe-instances --instance-ids i-0961f3cbb3722fd26

# Check network interfaces
aws ec2 describe-network-interfaces --filters "Name=group-id,Values=sg-017d67e2ca8be1c68"
```

---

## 👤 Author

**Moustafa Sakr**  
Lab completed on: June 29, 2026
```

---
