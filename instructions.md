# Minecraft Bedrock Server Setup Guide

## Overview

This guide sets up a free Minecraft Bedrock server on Oracle Cloud with:
- Self-hosted BedrockConnect (for Nintendo Switch access)
- Web-based control panel
- Zero monthly cost (except Nintendo Switch Online if using Switch)

**Architecture:**
```
Nintendo Switch
      │
      ▼ (DNS query for "hivebedrock.network")
┌─────────────────┐
│ BedrockConnect  │ ◄── Returns own IP instead of Hive's
│ (DNS + Menu UI) │
│ Port 53 + 19132 │
└────────┬────────┘
         │ "Transfer to port 19133"
         ▼
┌─────────────────┐
│ Minecraft       │
│ Bedrock Server  │ ◄── Actual gameplay happens here
│ Port 19133      │
└─────────────────┘
```

**Components:**
| Component | Purpose | Cost |
|-----------|---------|------|
| Oracle Cloud VM | Hosts Minecraft + BedrockConnect | Free tier |
| Docker | Runs server containers | Free |
| BedrockConnect | DNS trick + menu for Switch to connect | Free (self-hosted) |
| Minecraft Bedrock Server | Actual game server with worlds | Free |
| Nintendo Switch Online | Required for Switch online play | ~$20/year |
| Next.js Control Panel | Web UI to manage server | Free (Vercel) |

**Note:** BedrockConnect is only a redirect service with a server selection UI. It does NOT host Minecraft worlds - the actual Minecraft Bedrock Server container handles all gameplay.

---

## PHASE 1: Oracle Cloud Setup (Web Console)

### Step 1.1: Create Oracle Cloud Account

1. Go to oracle.com/cloud/free
2. Sign up (need credit card but won't charge on free tier)
3. Choose region closest to you (e.g., US East for NA)

### Step 1.2: Create VM Instance

In Oracle Console → Compute → Instances → Create Instance

1. **Name:** `minecraft-bedrock`
2. **Image:** Ubuntu 22.04 (under Platform Images)
3. **Shape:** Click "Change Shape" → Ampere (ARM) → VM.Standard.A1.Flex → 2 OCPUs, 12GB RAM (stays in free tier)
4. **Networking:** Use default VCN (public IP will be assigned later)
5. **SSH Keys:** Click "Generate SSH key pair" → Download both private and public keys
6. Click **Create**
7. Wait ~2min for provisioning

### Step 1.3: Assign Public IP (Reserved)

The VM may not have a public IP by default. To assign one:

1. Go to your instance → **Networking** tab
2. Click on the **Primary VNIC** link
3. Go to **IP administration** tab
4. Click the **three dots (⋯)** next to your private IP
5. Click **Edit**
6. Select **Reserved public IP** → **Create new reserved public IP**
7. Name it `minecraft-ip` → Click **Update**
8. **Note the public IP address** - you'll need this throughout setup

### Step 1.4: Open Firewall Ports (Security List)

Go to: Networking → Virtual Cloud Networks → Your VCN → Security Lists → Default Security List

Add these **Ingress Rules**:

| Source CIDR | Protocol | Port | Description |
|-------------|----------|------|-------------|
| `0.0.0.0/0` | UDP | 53 | DNS (BedrockConnect) |
| `0.0.0.0/0` | UDP | 19132 | BedrockConnect server list |
| `0.0.0.0/0` | UDP | 19133 | Minecraft Server |

### Step 1.5: Get API Credentials (Optional - for control panel)

1. Profile icon (top right) → User Settings
2. Resources → API Keys → Add API Key
3. Download private key (oci_api_key.pem)
4. Copy the config preview shown and save it

### Step 1.6: Get Instance OCID (Optional - for control panel)

Go to your instance page and copy the full OCID (starts with `ocid1.instance.oc1...`)

---

## PHASE 2: Setup VM (SSH)

### Step 2.1: Connect via SSH

```bash
ssh -i /path/to/your-private-key ubuntu@<your-oracle-public-ip>
```

If you get a permissions error:
```bash
chmod 600 /path/to/your-private-key
```

### Step 2.2: Install Docker

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sudo sh

# Add ubuntu user to docker group
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo apt install docker-compose -y
```

**Log out and back in** for group changes to take effect:
```bash
exit
# Then SSH back in
```

Verify installation:
```bash
docker --version
docker-compose --version
```

### Step 2.3: Setup Minecraft Server + BedrockConnect

```bash
# Create directory
mkdir -p ~/minecraft && cd ~/minecraft
```

Create the docker-compose.yml with both services:

```bash
cat > docker-compose.yml << 'EOF'
version: "3.8"
services:
  minecraft-bedrock:
    image: itzg/minecraft-bedrock-server
    container_name: minecraft-bedrock
    environment:
      EULA: "TRUE"
      SERVER_NAME: "Charlie's World"
      GAMEMODE: survival
      DIFFICULTY: easy
      MAX_PLAYERS: 10
      ONLINE_MODE: "false"
      ALLOW_CHEATS: "true"
    ports:
      - "19133:19132/udp"
    volumes:
      - ./data:/data
    restart: unless-stopped
    stdin_open: true
    tty: true

  bedrockconnect:
    image: pugmatt/bedrockconnect
    container_name: bedrockconnect
    ports:
      - "19132:19132/udp"
      - "53:53/udp"
    environment:
      NODB: "true"
      CUSTOM_SERVERS: '[{"name": "Charlies World", "iconUrl": "https://i.imgur.com/nhumQVP.png", "address": "YOUR_PUBLIC_IP", "port": 19133}]'
    restart: unless-stopped
EOF
```

**Replace YOUR_PUBLIC_IP** with your actual Oracle public IP:
```bash
sed -i 's/YOUR_PUBLIC_IP/<your-actual-ip>/g' docker-compose.yml
```

### Step 2.4: Configure VM Firewall (iptables)

```bash
# Open required ports
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 53 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 19132 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 19133 -j ACCEPT

# Save rules
sudo netfilter-persistent save
```

### Step 2.5: Start the Servers

```bash
cd ~/minecraft
docker-compose up -d

# Check both containers are running
docker ps

# Watch Minecraft logs (Ctrl+C to exit when you see "Server started")
docker logs -f minecraft-bedrock
```

### Step 2.6: Configure Nintendo Switch

**Prerequisites:** Nintendo Switch Online subscription is required (~$20/year)

On your Nintendo Switch:

1. Go to **System Settings** → **Internet** → **Your WiFi Network** → **Change Settings**
2. Set **DNS Settings** to **Manual**
3. **Primary DNS:** `104.238.130.180` (public BedrockConnect - or your Oracle IP if self-hosting DNS)
4. **Secondary DNS:** `8.8.8.8`
5. Save and reconnect to WiFi
6. Test connection (Settings → Internet → Test Connection) to force DNS refresh

### Step 2.7: Connect from Switch

1. Open **Minecraft** on Switch
2. Go to **Play** → **Servers** tab
3. Click any **Featured Server** (like "The Hive" or "Lifeboat")
4. You'll see the **BedrockConnect server list** instead of the actual featured server
5. Click **"Connect to a Server"**
6. Enter: **Address:** `<your-oracle-ip>`, **Port:** `19133`
7. Connect and play!

**Tip:** You can add the server to your BedrockConnect favorites so you don't have to type the IP each time.

---

## PHASE 3: Control Panel (GitHub + Vercel)

### Step 3.1: Create GitHub Repository

1. Go to github.com
2. New Repository → Name: `minecraft-control-panel`
3. Public, skip README
4. Create

### Step 3.2: Setup Vercel

1. Go to vercel.com → Sign up with GitHub
2. Import Project → Select `minecraft-control-panel`
3. Don't deploy yet - we'll add code first

### Step 3.3: Code the Control Panel (Claude Code)

Use Claude Code to generate a Next.js 14 app with:
- Start/Stop server buttons
- Server status display
- World list
- Upload behavior/resource packs
- Mobile-friendly, kid-safe UI

### Step 3.4: Push to GitHub

Initialize git, commit, and push to your repository.

### Step 3.5: Setup Vercel Environment Variables

In Vercel dashboard → Your project → Settings → Environment Variables:

```
ORACLE_VM_IP=<your-oracle-public-ip>
API_SECRET=<make-up-a-strong-password>
```

### Step 3.6: Deploy

Vercel auto-deploys on push. Visit your-app.vercel.app

---

## PHASE 4: Server Management API (Add to VM)

SSH into your VM and set up the management API:

### Step 4.1: Create Management Script

```bash
cd ~/minecraft

cat > manage.sh << 'EOF'
#!/bin/bash

case "$1" in
  start)
    docker-compose up -d
    echo "Server starting..."
    ;;
  stop)
    docker-compose down
    echo "Server stopped"
    ;;
  restart)
    docker-compose restart
    echo "Server restarted"
    ;;
  status)
    docker-compose ps
    ;;
  worlds)
    ls -1 ./data/worlds/ 2>/dev/null || echo "No worlds yet"
    ;;
  *)
    echo "Usage: $0 {start|stop|restart|status|worlds}"
    exit 1
esac
EOF

chmod +x manage.sh
```

### Step 4.2: Install Flask API

```bash
sudo apt install python3-pip -y
pip3 install flask flask-cors

cat > api.py << 'EOF'
from flask import Flask, jsonify, request
from flask_cors import CORS
import subprocess
import os

app = Flask(__name__)
CORS(app)

API_SECRET = os.getenv('API_SECRET', 'change-me-please')

def check_auth():
    auth = request.headers.get('Authorization')
    return auth == f'Bearer {API_SECRET}'

@app.route('/server/<action>', methods=['POST'])
def server_action(action):
    if not check_auth():
        return jsonify({'error': 'Unauthorized'}), 401

    result = subprocess.run(['./manage.sh', action],
                          capture_output=True, text=True, cwd='/home/ubuntu/minecraft')
    return jsonify({'output': result.stdout, 'error': result.stderr})

@app.route('/worlds', methods=['GET'])
def list_worlds():
    if not check_auth():
        return jsonify({'error': 'Unauthorized'}), 401

    result = subprocess.run(['./manage.sh', 'worlds'],
                          capture_output=True, text=True, cwd='/home/ubuntu/minecraft')
    worlds = [w for w in result.stdout.strip().split('\n') if w]
    return jsonify({'worlds': worlds})

@app.route('/health', methods=['GET'])
def health():
    return jsonify({'status': 'ok'})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF
```

### Step 4.3: Create Systemd Service

```bash
sudo tee /etc/systemd/system/minecraft-api.service << 'EOF'
[Unit]
Description=Minecraft Management API
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/minecraft
Environment="API_SECRET=your-secret-here"
ExecStart=/usr/bin/python3 /home/ubuntu/minecraft/api.py
Restart=always

[Install]
WantedBy=multi-user.target
EOF
```

Edit the service to set your API secret:
```bash
sudo nano /etc/systemd/system/minecraft-api.service
# Change "your-secret-here" to your actual secret
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable minecraft-api
sudo systemctl start minecraft-api
```

### Step 4.4: Open API Port

Add to Oracle Cloud Security List:

| Source CIDR | Protocol | Port | Description |
|-------------|----------|------|-------------|
| `0.0.0.0/0` | TCP | 5000 | Management API |

On VM:
```bash
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 5000 -j ACCEPT
sudo netfilter-persistent save
```

---

## PHASE 5: Connect Everything

Update your Next.js control panel to call the VM's management API:

**API Endpoints:**
- `POST /server/start` - Start server
- `POST /server/stop` - Stop server
- `POST /server/restart` - Restart server
- `GET /worlds` - List worlds
- `GET /health` - Health check

All endpoints (except /health) require header: `Authorization: Bearer <API_SECRET>`

---

## You're Done!

**Charlie can now:**
1. Visit your-app.vercel.app on any device
2. Click "Start Server" to boot Minecraft
3. On Switch: Change DNS, click any featured server, select your server from BedrockConnect
4. Play!
5. Click "Stop Server" when done

**Costs:**
- Oracle Cloud: $0/month (free tier)
- Vercel: $0/month (free tier)
- Nintendo Switch Online: ~$20/year (required for Switch)

---

## Quick Reference

### Server Commands (on VM)
```bash
cd ~/minecraft
docker-compose up -d        # Start all services
docker-compose down         # Stop all services
docker-compose logs -f      # View logs
docker ps                   # Check running containers
```

### Ports Used
| Port | Protocol | Service |
|------|----------|---------|
| 53 | UDP | BedrockConnect DNS |
| 19132 | UDP | BedrockConnect (server list UI) |
| 19133 | UDP | Minecraft Server (actual gameplay) |
| 5000 | TCP | Management API |

### Troubleshooting

**Can't connect from Switch:**
1. Ensure you have Nintendo Switch Online subscription
2. Verify DNS is set correctly on Switch (Primary: 104.238.130.180)
3. Test connection in Switch settings to refresh DNS
4. Restart Minecraft completely (close and reopen)
5. Check BedrockConnect is running: `docker logs bedrockconnect`

**Server not starting:**
1. Check logs: `docker logs minecraft-bedrock`
2. Verify docker-compose.yml syntax: `docker-compose config`
3. Ensure ports aren't in use: `sudo netstat -ulnp | grep 1913`

**BedrockConnect shows but can't connect to your server:**
1. Verify Minecraft server is running: `docker ps`
2. Check you're using port 19133 (not 19132)
3. Verify Oracle firewall rules include UDP 19133
4. Check VM iptables: `sudo iptables -L -n | grep 19133`
