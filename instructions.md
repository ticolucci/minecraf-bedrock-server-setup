PHASE 1: Oracle Cloud Setup (Web Console)
Step 1.1: Create Oracle Cloud Account

Go to oracle.com/cloud/free
Sign up (need credit card but won't charge on free tier)
Choose region closest to you (e.g., US East for NA)

Step 1.2: Create VM Instance

In Oracle Console → Compute → Instances → Create Instance
Name: minecraft-bedrock
Image: Ubuntu 22.04 (under Platform Images)
Shape: Click "Change Shape" → Ampere (ARM) → VM.Standard.A1.Flex → 2 OCPUs, 12GB RAM (stays in free tier)
Networking: Use default VCN, assign public IP
SSH Keys: Click "Generate SSH key pair" → Download both private and public keys (you'll need these)
Click Create
Wait ~2min, then note the Public IP address shown

Step 1.3: Open Firewall Ports

Same page → Subnet → Default Security List
Add Ingress Rule:

Source CIDR: 0.0.0.0/0
IP Protocol: UDP
Destination Port: 19132


Save

Step 1.4: Get API Credentials

Profile icon (top right) → User Settings
Resources → API Keys → Add API Key
Download private key (oci_api_key.pem)
Copy the config preview shown - save this text somewhere, looks like:

[DEFAULT]
user=ocid1.user.oc1..aaa...
fingerprint=aa:bb:cc...
tenancy=ocid1.tenancy.oc1..aaa...
region=us-ashburn-1
key_file=<path>
Step 1.5: Get Instance OCID

Go back to your instance page
Copy the full OCID (starts with ocid1.instance.oc1...)


PHASE 2: Setup VM (SSH from Mobile)
You'll need an SSH app. Install Termius (free, iOS/Android) or use your browser at https://shell.cloud.google.com if you have a Google account.
Step 2.1: Connect via SSH
In Termius:

New Host
Hostname: <your-oracle-public-ip>
Username: ubuntu
Key: Import the private key you downloaded in Step 1.2
Connect

Step 2.2: Install Docker (Copy-paste each block)
bash# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add ubuntu user to docker group
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo apt install docker-compose -y

# Reboot to apply group changes
sudo reboot
Wait 1 minute, reconnect SSH, then verify:
bashdocker --version
docker-compose --version
Step 2.3: Setup Minecraft Server
bash# Create directory structure
mkdir -p ~/minecraft/{worlds,behavior_packs,resource_packs,config}
cd ~/minecraft

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  bedrock:
    image: itzg/minecraft-bedrock-server:latest
    container_name: minecraft-bedrock
    ports:
      - "19132:19132/udp"
    environment:
      EULA: "TRUE"
      GAMEMODE: "survival"
      DIFFICULTY: "easy"
      LEVEL_NAME: "Bedrock level"
      MAX_PLAYERS: "10"
      ALLOW_CHEATS: "true"
      SERVER_NAME: "Charlie's Server"
    volumes:
      - ./worlds:/data/worlds
      - ./behavior_packs:/data/behavior_packs
      - ./resource_packs:/data/resource_packs
      - ./config:/data/config
    restart: unless-stopped
    stdin_open: true
    tty: true
EOF

# Start the server (first time setup)
docker-compose up -d

# Check logs to see it's working
docker-compose logs -f
```

Press Ctrl+C to exit logs when you see "Server started"

**Step 2.4: Test Connection**
- On Charlie's Switch, go to Minecraft → Play → Servers → Add Server
- Server Name: Dad's Server
- Server Address: `<oracle-public-ip>`
- Port: `19132`
- Try connecting!

---

## **PHASE 3: Control Panel (GitHub + Vercel)**

**Step 3.1: Create GitHub Repo (Mobile Browser)**
1. Go to github.com (mobile site)
2. New Repository → Name: `minecraft-control-panel`
3. Public, skip README
4. Create

**Step 3.2: Setup Vercel (Mobile Browser)**
1. Go to vercel.com → Sign up with GitHub
2. Import Project → Select `minecraft-control-panel`
3. Don't deploy yet - we'll add code first

**Step 3.3: Code the Control Panel (Claude Code)**

Open Claude Code (mobile app or claude.ai) and start a new session. Copy-paste this prompt:
```
I need a Next.js 14 app (App Router) for a Minecraft Bedrock server control panel. 

Tech stack:
- Next.js 14 with App Router
- TypeScript
- Tailwind CSS
- Oracle Cloud API integration

Features needed:
1. Start/Stop server (calls Oracle Cloud API to start/stop VM instance)
2. Server status display (running/stopped)
3. List worlds (reads from server via API)
4. Upload behavior packs (.mcpack files)
5. Upload resource packs (.mcpack files)
6. Restart server button

Environment variables needed:
- ORACLE_TENANCY_ID
- ORACLE_USER_ID
- ORACLE_FINGERPRINT
- ORACLE_REGION
- ORACLE_INSTANCE_ID
- ORACLE_PRIVATE_KEY (base64 encoded)
- ORACLE_VM_IP
- API_SECRET (for securing endpoints)

Create:
1. app/page.tsx - Main dashboard with all controls
2. app/api/server/[action]/route.ts - Start/stop/restart endpoints
3. app/api/worlds/route.ts - List worlds
4. app/api/upload/route.ts - Upload packs
5. lib/oracle.ts - Oracle Cloud API client
6. Simple auth with hardcoded password (env var)

Make UI mobile-friendly, simple, and kid-safe (big buttons, clear labels).
Use Server Actions where appropriate.
Include error handling and loading states.

Generate the complete project structure.
```

**Step 3.4: Push to GitHub (Claude Code)**

After Claude Code generates the project, in the same session:
```
Now help me:
1. Initialize git in this project
2. Add all files
3. Commit with message "Initial control panel"
4. Add remote: git@github.com:YOUR_USERNAME/minecraft-control-panel.git
5. Push to main branch

Give me the exact commands to run.
```

**Step 3.5: Setup Vercel Environment Variables**

In Vercel dashboard (mobile):
1. Your project → Settings → Environment Variables
2. Add each variable from the Oracle config you saved earlier:
```
ORACLE_TENANCY_ID=ocid1.tenancy.oc1..aaa...
ORACLE_USER_ID=ocid1.user.oc1..aaa...
ORACLE_FINGERPRINT=aa:bb:cc:...
ORACLE_REGION=us-ashburn-1
ORACLE_INSTANCE_ID=ocid1.instance.oc1...
ORACLE_VM_IP=<your-oracle-public-ip>
API_SECRET=<make-up-a-strong-password>
```

For `ORACLE_PRIVATE_KEY`: You need to base64 encode the .pem file. In Claude Code session:
```
I have an Oracle API private key file. Help me:
1. Read the file
2. Base64 encode it
3. Show me the result to copy

The file is at: /path/to/oci_api_key.pem
Copy that base64 string into Vercel.
Step 3.6: Deploy

Vercel → Deployments → Redeploy
Wait ~2min
Visit your-app.vercel.app


PHASE 4: Server Management API (Add to VM)
SSH back into Oracle VM:
bashcd ~/minecraft

# Create management API script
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
    ls -1 ./worlds/
    ;;
  *)
    echo "Usage: $0 {start|stop|restart|status|worlds}"
    exit 1
esac
EOF

chmod +x manage.sh

# Install simple HTTP API (using Python)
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
                          capture_output=True, text=True)
    return jsonify({'output': result.stdout, 'error': result.stderr})

@app.route('/worlds', methods=['GET'])
def list_worlds():
    if not check_auth():
        return jsonify({'error': 'Unauthorized'}), 401
    
    result = subprocess.run(['./manage.sh', 'worlds'],
                          capture_output=True, text=True)
    worlds = result.stdout.strip().split('\n')
    return jsonify({'worlds': worlds})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

# Create systemd service for API
sudo cat > /etc/systemd/system/minecraft-api.service << 'EOF'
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

# Edit the service file to add your actual secret
sudo nano /etc/systemd/system/minecraft-api.service
# Change "your-secret-here" to match your API_SECRET from Vercel

# Enable and start the API
sudo systemctl daemon-reload
sudo systemctl enable minecraft-api
sudo systemctl start minecraft-api

# Open port 5000 in OS firewall
sudo ufw allow 5000/tcp
```

---

## **PHASE 5: Connect Everything**

Update your Next.js control panel to call the VM's API. In Claude Code:
```
Update the Oracle API integration to instead call my VM's management API at http://<ORACLE_VM_IP>:5000

The VM API endpoints are:
- POST /server/start
- POST /server/stop  
- POST /server/restart
- GET /worlds

All require Authorization: Bearer <API_SECRET> header.

Update lib/oracle.ts and all API routes to use this instead of Oracle Cloud API directly.
Push changes, Vercel auto-deploys.

YOU'RE DONE!
Your kid can now:

Visit your-app.vercel.app on any device
Click "Start Server" → VM boots, Minecraft starts
Connect from Switch
Click "Stop Server" when done → VM shuts down, saves world

To add mods/add-ons:

Download .mcpack from MCPEDL on phone
Use control panel upload feature
Restart server

Cost: $0/month (Oracle free tier + Vercel free tier)
