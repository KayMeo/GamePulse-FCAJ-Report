---
title: "Configure AWS Systems Manager"
date: 2026-12-19
weight: 2
chapter: false
pre: "<b>5.6.2. </b>"
---

## Objectives

Configure AWS Systems Manager to provide centralized management and secure administrative access to the GamePulse EC2 instance.

AWS Systems Manager allows administrators to interact with managed instances without requiring a direct inbound SSH connection.

## Step 1: Verify prerequisites

The EC2 instance requires the following components:

- An installed and running SSM Agent.
- An IAM role with Systems Manager permissions.
- Network connectivity to the required AWS Systems Manager service endpoints.
- An administrator with the appropriate IAM permissions.

The IAM role configuration is described in Section 5.6.1.

## Step 2: Verify SSM Agent

Ubuntu AWS images may include the SSM Agent as a preinstalled package.

For an installation managed through Snap, verify its status:

```bash
sudo snap services amazon-ssm-agent
```

For a system package installation, use:

```bash
sudo systemctl status amazon-ssm-agent
```

Use the command corresponding to the installed package.

The agent should be running and able to communicate with AWS Systems Manager.

## Step 3: Verify network connectivity

The SSM Agent communicates with AWS service endpoints through outbound HTTPS connections.

Ensure that the EC2 instance can establish the required outbound connections over TCP port `443`.

The GamePulse EC2 instance uses Internet connectivity to reach the AWS Systems Manager service endpoints.

A private deployment without Internet access can alternatively use the appropriate VPC interface endpoints.

## Step 4: Verify the managed node

1. Open the AWS Systems Manager console.
2. Navigate to **Fleet Manager**.
3. Open the managed nodes list.
4. Locate the GamePulse EC2 instance.
5. Verify that the instance is online.

![GamePulse Systems Manager managed node](/images/21-ssm-managed-node.png)

The online status indicates that the instance is registered with Systems Manager and communicating with the service.

## Step 5: Connect using Session Manager

1. Navigate to **EC2 > Instances**.
2. Select the GamePulse EC2 instance.
3. Select **Connect**.
4. Open the **Session Manager** tab.
5. Select **Connect**.

After establishing the session, execute basic verification commands:

```bash
whoami
uptime
cat /etc/os-release | grep PRETTY_NAME
```

![EC2 Session Manager connection](/images/09-ec2-connection.png)

The terminal session allows authorized administrators to inspect the operating system and manage application resources.

## Benefits of Session Manager

Session Manager provides several advantages:

- Administrative access without a direct inbound SSH connection.
- Access control through AWS IAM.
- Reduced reliance on SSH key distribution.
- Centralized management of registered instances.
- Support for session logging when explicitly configured.

The existing GamePulse deployment workflow still uses SSH. Session Manager provides an additional administrative access mechanism and a foundation for future deployment improvements.

## Expected result

The GamePulse EC2 instance appears as an online managed node in AWS Systems Manager.

Authorized administrators can establish terminal sessions through Session Manager without opening an additional inbound port for this access method.