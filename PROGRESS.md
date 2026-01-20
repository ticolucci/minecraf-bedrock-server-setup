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

**Components:**
- Oracle Cloud Free Tier VM (ARM, 2 OCPUs, 12GB RAM)
- Docker + Minecraft Bedrock Server (itzg/minecraft-bedrock-server)
- Next.js Control Panel (deployed on Vercel)
- Flask Management API (on VM)

---

## Current Progress

### Phase 1: Oracle Cloud Setup
- [x] Create Oracle Cloud account
- [x] Create VM instance (minecraft-bedrock, Ubuntu, ARM)
- [x] Assign public IP address (Reserved IP)
- [x] Configure Security List (UDP 19132 ingress rule)
- [ ] Get API credentials (for control panel - optional for basic setup)
- [ ] Get Instance OCID (for control panel - optional for basic setup)

### Phase 2: Setup VM
- [x] SSH into VM
- [x] Install Docker
- [x] Install Docker Compose
- [x] Create ~/minecraft directory
- [x] Create docker-compose.yml
- [x] Configure Oracle Cloud firewall (UDP 19132)
- [ ] Configure VM firewall (iptables UDP 19132)
- [ ] Start Minecraft server
- [ ] Verify server is running (docker logs)
- [ ] Test connection from Minecraft client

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
| VM Public IP | *(add after setup)* |
| Minecraft Port | 19132 (UDP) |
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

**Minecraft server commands (on VM):**
```bash
cd ~/minecraft
docker-compose up -d      # Start server
docker-compose down       # Stop server
docker-compose logs -f    # View logs
docker ps                 # Check running containers
```

---

## Next Step

**Currently:** Configure VM firewall and start Minecraft server

**Run these commands on the VM:**
```bash
# Open UDP port 19132
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 19132 -j ACCEPT
sudo netfilter-persistent save

# Start Minecraft server
cd ~/minecraft
docker-compose up -d
docker logs -f minecraft-bedrock
```

---

*Last updated: Phase 2 - VM firewall configuration pending*
