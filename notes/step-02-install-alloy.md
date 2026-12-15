# Step 2: Launch an EC2 server and install Grafana Alloy

## Goal
Create a server to monitor and install Grafana Alloy, the agent that collects metrics and logs and sends them to Grafana Cloud.

## Theory in short
- EC2 is a virtual Linux server that I rent from AWS.
- SSH is a secure remote terminal used to log in to that server.
- Grafana Alloy is an agent. It runs on the server, collects metrics (CPU, memory, disk) and logs, and pushes them to Grafana Cloud over HTTPS.
- apt is the Ubuntu package manager. To install Alloy, I first add Grafana's package repository and signing key.

## Part A: Launch the server in AWS Console
1. Opened EC2 and clicked Launch instance. Region: ap-south-1 (Mumbai).
2. Name: alloy-server.
3. Image: Ubuntu Server 24.04 LTS (free tier eligible).
4. Instance type: free tier eligible (t3.micro or t2.micro).
5. Created the key pair alloy-key (RSA, .pem). It downloads once and works as the password to log in.
6. Network: Allow SSH traffic from My IP only.
7. Storage: default 8 GB.
8. Clicked Launch instance and waited for state Running, then copied the Public IPv4 address.

## Part B: Connect and install (commands explained)

### 1. Prepare the key on my laptop (WSL)
mkdir -p ~/.ssh
- Creates the hidden folder ~/.ssh where SSH keys live. -p means no error if it already exists.

cp "/mnt/c/Users/<windows-user>/Downloads/alloy-key.pem" ~/.ssh/
- Copies the key from the Windows Downloads folder into WSL. The path is in quotes because the Windows folder name has a space. /mnt/c is how WSL sees the Windows C: drive.

chmod 400 ~/.ssh/alloy-key.pem
- Makes the key read-only for me. SSH refuses keys that other users can read.

ls -l ~/.ssh/alloy-key.pem
- Checks the permissions. It should show -r-------- .

### 2. Log in to the server
ssh -i ~/.ssh/alloy-key.pem ubuntu@<server-public-ip>
- ssh opens a remote terminal on the server. -i gives the key file. ubuntu is the default user on Ubuntu EC2. First time it asks about the fingerprint, and I typed yes.
- Success: the prompt changes to ubuntu@ip-172-31-9-150:~$ (now I am on the server).

### 3. Update the package list
sudo apt-get update
- Downloads the latest list of available packages. sudo runs the command as administrator.

sudo apt-get install -y gpg wget
- Installs gpg (checks signatures) and wget (downloads files). -y answers yes automatically. They were already installed.

### 4. Add the Grafana repository
sudo mkdir -p /etc/apt/keyrings
- Creates the folder that stores trusted signing keys.

wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
- Downloads Grafana's public signing key, converts it to the binary format apt needs, and saves it. This lets apt verify the Alloy package really comes from Grafana.

echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
- Adds the Grafana package source to the server. It prints the line back when it works.

cat /etc/apt/sources.list.d/grafana.list
- Checks that the file exists.

sudo apt-get update
- Reloads the package list so the new Grafana source is included. I should see a line with apt.grafana.com.

### 5. Install and start Alloy
sudo apt-get install -y alloy
- Installs Grafana Alloy (version 1.22.1, about 179 MB download).

sudo systemctl enable --now alloy
- systemctl controls services. enable means start Alloy automatically after every reboot. --now also starts it immediately.

sudo systemctl status alloy
- Shows the service status. I saw active (running) in green. q leaves the screen.

### 6. Where things are
- /etc/alloy/config.alloy is the Alloy configuration file (written in Step 4 of the trainer's list).
- /etc/default/alloy is the environment file for secrets (URLs, user IDs, token).

## Result
Alloy 1.22.1 is active (running) and enabled on boot. The server is ready to receive its configuration.

## Screenshots
To be added later in screenshots/.

## Issues faced and fixes
1. SSH connection timed out after my network changed. Cause: the security group allowed SSH only from my old IP. Fix: edited the inbound rule for SSH and set the source to My IP again.
2. apt said "Unable to locate package alloy". Cause: pasting many lines at once meant the repository file was never created. Fix: ran each command separately and confirmed the file with cat.
3. The key file is stored in a Windows folder with a space in its name, so the path needs quotes.

## Cost and safety
- Free tier only. Stop the instance when not in use (Instance state, Stop). The public IP changes after stop and start.
- The .pem key stays private and is never committed to GitHub.
