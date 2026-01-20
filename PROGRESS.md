# Minecraft Bedrock Server - Progress Tracker

## Claude Code Instructions

When working on this project, Claude Code should:

1. **Always read this file first** to understand current progress
2. **Use TodoWrite tool** to track tasks during the session
3. **Update this file** when major milestones are completed
4. **Reference `instructions.md`** for detailed steps on any phase
5. **Keep the user informed** of what step we're on and what's next

---

## Project Overview

**Goal:** Free Minecraft Bedrock server for Charlie with web-based control panel

**Architecture:**
```
Nintendo Switch
      │
      ▼ (DNS redirect)
BedrockConnect (menu UI) ──► Minecraft Server (actual gameplay)
Port 53 + 19132              Port 19133
```

**Components:**
- Oracle Cloud Free Tier VM (ARM, 2 OCPUs, 12GB RAM)
- Docker containers:
  - `itzg/minecraft-bedrock-server` - Actual game server
  - `pugmatt/bedrockconnect` - DNS trick + server list UI for Switch
- Next.js Control Panel (deployed on Vercel)
- Flask Management API (on VM)

**Important Notes:**
- BedrockConnect is ONLY a redirect service with a menu UI - it does NOT host Minecraft worlds
- Nintendo Switch Online subscription (~$20/year) is REQUIRED for Switch online play
- Alternative: Use phone/tablet ($7 one-time) or PC to avoid subscription

---

## Current Progress

### Phase 1: Oracle Cloud Setup
- [x] Create Oracle Cloud account
- [x] Create VM instance (minecraft-bedrock, Ubuntu, ARM)
- [x] Assign public IP address (Reserved IP)
- [x] Configure Security List - UDP 19132
- [x] Configure Security List - UDP 53 (DNS for BedrockConnect)
- [x] Configure Security List - UDP 19133 (Minecraft server)
- [ ] Get API credentials (optional - for control panel)
- [ ] Get Instance OCID (optional - for control panel)

### Phase 2: Setup VM
- [x] SSH into VM
- [x] Install Docker
- [x] Install Docker Compose
- [x] Create ~/minecraft directory
- [x] Create docker-compose.yml (Minecraft only - initial)
- [x] Configure VM firewall (iptables UDP 19132)
- [x] Start Minecraft server
- [x] Verify server is running
- [ ] Update docker-compose.yml to include BedrockConnect
- [ ] Configure VM firewall for BedrockConnect (UDP 53, 19133)
- [ ] Start both containers
- [ ] Configure Switch DNS
- [ ] Test connection from Switch via BedrockConnect

### Phase 3: Control Panel (Next.js + Vercel)
- [ ] Create GitHub repository
- [ ] Generate Next.js control panel code
- [ ] Push to GitHub
- [ ] Setup Vercel deployment
- [ ] Configure environment variables
- [ ] Deploy and test

### Phase 4: Server Management API
- [ ] Create manage.sh script
- [ ] Install Python Flask
- [ ] Create api.py
- [ ] Create systemd service
- [ ] Open port 5000 in firewall
- [ ] Test API endpoints

### Phase 5: Connect Everything
- [ ] Update control panel to use VM API
- [ ] Test full workflow (start/stop from web)
- [ ] Test Minecraft connection from Switch

---

## Server Details

| Item | Value |
|------|-------|
| VM Public IP | *(your Oracle IP)* |
| Minecraft Port | 19133 (UDP) |
| BedrockConnect Port | 19132 (UDP) |
| DNS Port | 53 (UDP) |
| API Port | 5000 (TCP) |
| SSH User | ubuntu |
| Server Name | Charlie's World |
| Game Mode | Survival |
| Difficulty | Easy |
| Max Players | 10 |

---

## Quick Commands Reference

**SSH into server:**
```bash
ssh -i /path/to/private-key ubuntu@<PUBLIC_IP>
```

**Server management (on VM):**
```bash
cd ~/minecraft
docker-compose up -d        # Start all services
docker-compose down         # Stop all services
docker-compose logs -f      # View all logs
docker logs minecraft-bedrock  # Minecraft logs only
docker logs bedrockconnect     # BedrockConnect logs only
docker ps                   # Check running containers
```

**Switch DNS Setup:**
- Primary DNS: `104.238.130.180` (public BedrockConnect)
- Secondary DNS: `8.8.8.8`
- Then click any featured server in Minecraft to see BedrockConnect menu

---

## Next Step

**Currently:** Add BedrockConnect to docker-compose and test Switch connection

**On your VM, run these commands:**

```bash
cd ~/minecraft
docker-compose down

# Update docker-compose.yml to include BedrockConnect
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

# Replace YOUR_PUBLIC_IP with your actual IP
sed -i 's/YOUR_PUBLIC_IP/<your-ip-here>/g' docker-compose.yml

# Open firewall ports
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 53 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 19133 -j ACCEPT
sudo netfilter-persistent save

# Start everything
docker-compose up -d
docker ps
```

**Then on Switch:**
1. Set DNS to `104.238.130.180`
2. Open Minecraft → Servers → Click "The Hive"
3. You should see BedrockConnect menu
4. Select "Connect to a Server" → Enter your IP and port 19133

---

*Last updated: Phase 2 - BedrockConnect setup pending, Nintendo Switch Online confirmed required*
