---
title: "Connect and Prepare the Environment"
weight: 3
chapter: false
pre: "<b>5.3.3. </b>"
---

### Objective

Prepare the EC2 environment with the software and system resources required to run the GamePulse application using Docker Compose.

### 1. Connect to the EC2 instance

The instance can be accessed through SSH using the configured key pair.

Alternatively, AWS Systems Manager Session Manager can be used after the required IAM permissions and SSM connectivity have been configured. The detailed configuration is presented in Section 5.6.

To connect using Session Manager:

1. Navigate to **EC2 → Instances**.
2. Select the GamePulse instance.
3. Select **Connect**.
4. Open the **Session Manager** tab.
5. Select **Connect**.

Verify the operating system and server status:

```bash
whoami
cat /etc/os-release | grep PRETTY_NAME
uptime
```

![EC2 terminal connection](/images/09-ec2-connection.png)

### 2. Update system packages

Update the package index and install the required system utilities.

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
```

### 3. Install Docker Engine and Docker Compose

Configure the official Docker package repository for Ubuntu.

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL \
  https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker and its required plugins.

```bash
sudo apt update

sudo apt install -y docker-ce docker-ce-cli \
  containerd.io docker-buildx-plugin \
  docker-compose-plugin

sudo systemctl enable --now docker
```

Verify the installed software.

```bash
docker --version
docker compose version
git --version
```

![Installed application environment](/images/10-ec2-environment.png)

Docker Compose is used to manage the GamePulse gateway, backend APIs and optional data collection pipeline.

If Session Manager starts as `ssm-user`, add the trusted `ubuntu` deployment account to the Docker group if needed and start a fresh login shell. Docker group membership grants root-equivalent privileges; restrict it to trusted administrators.

```bash
sudo usermod -aG docker ubuntu
sudo -iu ubuntu
docker ps
```

### 4. Configure swap memory

The t3.small instance provides 2 GiB of RAM. An additional 2 GiB swap file is configured to reduce the risk of memory exhaustion during temporary workload peaks.

On a new instance without an existing swap file, execute:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Configure the swap file to persist after reboot.

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Do not recreate the swap file if it has already been configured.

### 5. Verify system resources

Check the available memory, swap and disk capacity.

```bash
free -h
swapon --show
df -h /
```

![EC2 system resources](/images/11-ec2-resources.png)

Swap provides additional protection against temporary memory shortages but does not replace physical RAM or guarantee application performance.

### Expected result

- The EC2 instance is accessible.
- Ubuntu Server 24.04 LTS is operational.
- Docker Engine, Docker Compose and Git are installed.
- A 2 GiB swap file is available.
- The server is ready for application deployment.
