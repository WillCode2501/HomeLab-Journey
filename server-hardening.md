# Ubuntu Server Hardening

Locking down the Ubuntu VM so only my home network and my Tailscale devices can reach it.

| Layer | Tool | Status |
|---|---|---|
| Firewall | `ufw` | ✅ |
| Brute-force protection | `fail2ban` | ✅ |
| Automatic security updates | `unattended-upgrades` | ✅ (already on) |
| SSH key login | `ssh-keygen` | ⏭️ Skipped for now |

> **Tip:** Do this over SSH from PowerShell (`ssh youruser@<HOSTNAME>`), not the Proxmox console. Copy/paste works in PowerShell. It doesn't work well in the Proxmox console.

---

## 1. Firewall (ufw)

Check the current state:

```bash
sudo ufw status      # mine said: inactive
```

**Set defaults:** block everything coming in, allow everything going out.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Allow only what's needed, from the home network only.** Replace `<LAN-SUBNET>` with yours, e.g. `192.168.1.0/24`.

```bash
sudo ufw allow from <LAN-SUBNET> to any port 22 proto tcp      # SSH
sudo ufw allow from <LAN-SUBNET> to any app Samba              # file sharing
sudo ufw allow from <LAN-SUBNET> to any port 5357 proto tcp    # Windows network discovery (wsdd)
sudo ufw allow from <LAN-SUBNET> to any port 3702 proto udp    # Windows network discovery (wsdd)
```

**Allow everything over Tailscale** so remote access keeps working:

```bash
sudo ufw allow in on tailscale0
```

**Turn it on** (type `y` at the SSH warning, since the SSH rule is already in place):

```bash
sudo ufw enable
sudo ufw status verbose
```

> ⚠️ **Check for old "Anywhere" rules.** Mine had leftover `Samba ALLOW IN Anywhere` rules from the original Samba setup. They cancel out the home-only restriction. Remove them:
> ```bash
> sudo ufw delete allow Samba
> ```

**Final rules should look like:**

```
22/tcp                    ALLOW IN    <LAN-SUBNET>
137,138/udp (Samba)       ALLOW IN    <LAN-SUBNET>
139,445/tcp (Samba)       ALLOW IN    <LAN-SUBNET>
5357/tcp                  ALLOW IN    <LAN-SUBNET>
3702/udp                  ALLOW IN    <LAN-SUBNET>
Anywhere on tailscale0    ALLOW IN    Anywhere
```

**Test:** open the share at home **and** from your phone on mobile data with Tailscale on. Both should work.

**Why:** with no firewall, any device that reaches the VM can try every service on it. Default-deny means only what's listed gets in. If another device on the home network gets infected, the damage is limited.

> **Can't lock yourself out:** the Proxmox console (VM → Console) doesn't go through ufw.

---

## 2. fail2ban

```bash
sudo NEEDRESTART_MODE=a apt install fail2ban -y
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

```
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
`- Actions
   |- Currently banned: 0
```

**Default behavior:** 5 failed SSH logins within 10 minutes means that IP is banned for 10 minutes. That includes you. If you lock yourself out, wait 10 minutes or use the Proxmox console.

**Why:** password guessing is one of the most common attacks on SSH. Password login is still on (no SSH keys yet), so this matters.

> `NEEDRESTART_MODE=a` skips the purple "restart services?" screen. See [lessons learned](./lessons-learned.md).

---

## 3. Automatic Security Updates

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Already on if you see:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

If not:

```bash
sudo NEEDRESTART_MODE=a apt install unattended-upgrades -y
printf 'APT::Periodic::Update-Package-Lists "1";\nAPT::Periodic::Unattended-Upgrade "1";\n' | sudo tee /etc/apt/apt.conf.d/20auto-upgrades
```

**Why:** the server went 9 months without updates. This installs **security** patches daily on its own. Big upgrades, like 22.04 → 24.04, still need a person.

---

## 4. SSH Keys (Skipped — For Later)

SSH keys replace your password with a key pair:

- **Private key** stays on your PC and is never shared.
- **Public key** goes on the server.
- At login, the server sends a challenge only your private key can answer. No password crosses the network.

Once keys work, password login can be turned off. Then a stolen password alone can't get anyone in.

```powershell
# On Windows (PowerShell)
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh youruser@<HOSTNAME> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

> Back up the private key. If you lose it after turning off passwords, you'll need the Proxmox console to get back in.

---

## Next Step

→ [Lessons learned](./lessons-learned.md)
