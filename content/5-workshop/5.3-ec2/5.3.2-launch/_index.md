---
title: "Launch an EC2 Instance"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

### Objective

Launch an Amazon EC2 instance to host the GamePulse application and its containerized services.

### 1. Configure the EC2 instance

1. Open the AWS Management Console.
2. Navigate to **EC2 → Instances**.
3. Select **Launch instances**.
4. Configure the instance using the following specifications:

| Parameter | Configuration |
|---|---|
| Region | Asia Pacific (Sydney) |
| Operating system | Ubuntu Server 24.04 LTS |
| Architecture | 64-bit (x86) |
| Instance type | t3.small |
| vCPU | 2 |
| Memory | 2 GiB |
| Storage | 30 GiB gp3 |
| Network | Public subnet |
| Public IPv4 | Enabled |

5. Select or create a key pair for administrative access.
6. Select the VPC, public subnet and security group configured in the previous section.
7. Review the configuration and select **Launch instance**.

### 2. Verify the instance status

Navigate to the EC2 instance list and verify that the instance state is **Running**.

![EC2 instance summary](/images/06-ec2-instance.png)

### 3. Verify the instance configuration

Open the **Details** tab to review the operating system, AMI and instance settings.

Termination protection is enabled in the GamePulse deployment to reduce the risk of accidental instance termination.

![EC2 instance details](/images/07-ec2-details.png)

### 4. Verify EBS storage

Open the **Storage** tab and verify that the instance has a 30 GiB General Purpose SSD (gp3) volume.

![EC2 storage configuration](/images/08-ec2-storage.png)

The EBS volume provides storage for the operating system, Docker images, application files and temporary processing data.

### Expected result

The EC2 instance is running in the public subnet and is ready for application environment preparation.
