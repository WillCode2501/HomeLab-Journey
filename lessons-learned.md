# Lessons Learned

Real errors hit during setup and exactly how they were fixed. No sugar-coating.

---

## 1. SQUASHFS Error When Booting the Proxmox USB

**What happened:**
After flashing the Proxmox ISO with Rufus and trying to boot from it, the install process threw a SQUASHFS error and wouldn't continue.

**Root cause:**
The USB write had corrupted data — some blocks didn't write correctly.

**Fix:**
Re-flash the USB in Rufus with **bad block checking enabled**. In Rufus, before writing, check the option to scan for bad blocks. The re-flash took longer but succeeded, and the installer booted cleanly.

**Takeaway:**
If a bootable USB fails with filesystem errors, re-flash with bad block checking before assuming the ISO is corrupt.

---

## 2. KVM Virtualization Warning During Proxmox Install

**What happened:**
Proxmox showed a warning during installation saying KVM hardware virtualization was not detected or not enabled.

**What I thought:**
Assumed VT-x wasn't enabled and something was wrong with the hardware.

**Reality:**
VT-x *was* already enabled in BIOS. The warning was a false alarm — Proxmox sometimes shows this during install even when virtualization is active.

**Fix:**
Clicked through and continued the install anyway. Proxmox installed and ran KVM VMs without any issue.

**Where VT-x lives on the HP 410-030:**
`BIOS → Security → System Security → Virtualization Technology (VTx) → Enabled`
Access BIOS via: power on → press **Esc** → **F9**

**Takeaway:**
Don't let this warning stop you. Verify VT-x is enabled in BIOS, then proceed regardless of the warning.

---

## 3. Browser SSL Certificate Warning on Proxmox Web UI

**What happened:**
When navigating to `https://<PROXMOX-IP>`, the browser threw a security warning about an untrusted certificate.

**Why it happens:**
Proxmox ships with a self-signed certificate. Browsers don't trust self-signed certs by default.

**Fix:**
Click **Advanced → Proceed to site** (wording varies by browser). This is safe on a local network.

**Longer fix (optional):**
Generate a proper certificate using Let's Encrypt if you expose Proxmox externally — but not necessary for a home lab on a private network.

---

## 4. "No Valid Subscription" Popup in Proxmox

**What happened:**
Every time you log into the Proxmox UI, a popup says "You do not have a valid subscription for this server."

**Why it happens:**
Proxmox is free to use but nags you to buy an enterprise support subscription.

**Fix:**
Run this in the Proxmox shell (Nodes → Shell):

```bash
sed -i.bak "s/data.status !== 'Active'/false/" /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js
systemctl restart pveproxy
```

Refresh the browser — popup is gone. No subscription needed for home lab use.

> ⚠️ This edit may be overwritten by Proxmox updates. Re-run the command after major updates if the popup returns.

---

## 5. Server Hadn't Updated in 9 Months (Enterprise Repo)

**What happened:**
After not logging in for a while, the node had been up for 281 days. Task History showed `Update package database` → **Error: command 'apt-get update' failed**.

**Root cause:**
Proxmox ships with the **enterprise** repositories enabled. Without a paid subscription, they refuse downloads, so every update silently failed. The popup fix in #4 only hides the nag. It doesn't fix updates.

**Fix:**
pve → Updates → Repositories → disable both **enterprise** rows (pve and ceph) → **Add** → **No-Subscription**. See [maintenance.md](./maintenance.md).

**Takeaway:**
Fix the repos right after installing Proxmox. Hiding the subscription popup isn't enough.

---

## 6. "Site Can't Be Reached" After Rebooting the Node

**What happened:**
After the reboot, the browser timed out on the Proxmox web UI. I plugged a monitor back in to troubleshoot.

**What I checked:**
`ip a` and `cat /etc/network/interfaces`. The NIC was UP, `vmbr0` had the right IP, and `bridge-ports` matched. Nothing was wrong.

**Reality:**
The server just needed a few more minutes to finish booting the new kernel. The page loaded on the next try.

**Takeaway:**
Wait 3–5 minutes after a kernel update before panicking. Use `https://<PROXMOX-IP>:8006`, with both `https` and `:8006`. If it really is down, a common cause after kernel updates is the NIC getting renamed, so `bridge-ports` no longer matches.

> 🔒 When you're done at the physical console, run `clear` then `exit`. Don't leave a root shell open on an unattended screen.

---

## 7. Stuck at "Second Login Factor Required"

**What happened:**
After setting up 2FA, the login popup seemed to accept no input.

**Fix:**
Click the right tab at the top of the popup (**TOTP App** vs **Recovery Key**), then click inside the code box. A refresh (F5) also helps.

**If truly locked out:**
At the server's physical console (no 2FA there):
```bash
pveum user tfa delete root@pam
```

---

## 8. Purple "Daemons Using Outdated Libraries" Screen Froze Over SSH

**What happened:**
Installing a package over SSH (Windows Terminal) popped up a purple `needrestart` dialog. Arrow keys printed `^[[B` instead of moving, and Enter did nothing.

**Fix:**
Close the terminal and reconnect. The package was already installed. Then clean up:
```bash
sudo dpkg --configure -a
sudo systemctl restart wsdd     # the service it was asking about
```

**Prevent it:**
```bash
# One command
sudo NEEDRESTART_MODE=a apt install <package> -y

# Or permanently
sudo sed -i "s/#\$nrconf{restart} = 'i';/\$nrconf{restart} = 'a';/" /etc/needrestart/needrestart.conf
```

---

## 9. Can't Paste into the Proxmox Console

**What happened:**
Long commands couldn't be pasted into the VM's noVNC console.

**Fix:**
SSH from PowerShell instead: `ssh youruser@<HOSTNAME>`. Right-click or Ctrl+V pastes normally. If SSH is refused: `sudo apt install openssh-server -y` from the console once.

---

## 10. `lvextend` Failed — Typos

**What happened:**
While expanding the disk, `lvextend` errored twice: `invalid option -- '1'` and `Logical volume unbuntu-lv not found`.

**Fix:**
It's `-l` (lowercase L), not `-1`, and `ubuntu-lv`, not `unbuntu-lv`:
```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

**Takeaway:**
Copy and paste disk commands over SSH. Don't retype them.

---

## 11. Ubuntu Only Used Half the Disk

**What happened:**
The VM had a 30GB disk, but `/` was only 15GB.

**Root cause:**
The Ubuntu Server installer's default LVM layout leaves about half the volume group unallocated. `sudo vgs` showed 15GB in `VFree`.

**Fix:**
`lvextend` reclaimed it along with the new space. See [storage-expansion.md](./storage-expansion.md).

---

## 12. Old ufw Rules Allowed Samba from Anywhere

**What happened:**
After adding home-network-only firewall rules, `ufw status` still showed `Samba ALLOW IN Anywhere`, left over from the original Samba setup.

**Fix:**
```bash
sudo ufw delete allow Samba
```

**Takeaway:**
Always read the full `ufw status` after adding rules. Old broad rules override your careful new ones.

---

## 13. Windows Shows the Share as "0 bytes"

**What happened:**
After growing the share to 128GB, Properties on the share shortcut still said 0 bytes.

**Reality:**
Network **shortcuts** never show size. Map it as a drive (This PC → Map network drive) to see real free space.

---

*More entries will be added as new issues are encountered.*
