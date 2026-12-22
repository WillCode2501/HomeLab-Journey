# Proxmox Maintenance & Updates

How I brought the server back up to date after about 9 months of no maintenance (node uptime was 281 days). Proxmox went from **9.1.1 → 9.3.1**.

Follow these in order. Each step says **what** to do and **why**.

---

## Step 1 — Back Up the VM First

**Where:** Left panel → **pve** → **100 (ubuntu-server)** → middle menu **Backup** → **Backup now**

| Setting | Value |
|---|---|
| Storage | `local` |
| Mode | **Stop** (VM off) or **Snapshot** (VM running) |
| Compression | ZSTD (default) |

Wait for **TASK OK**. The backup shows in the list as `vzdump-qemu-100-<date>.vma.zst`.

**Why:** Updates can break things. A backup means you can restore the VM to a working state. I had **zero** backups before this.

> ⚠️ If the **Storage** dropdown is empty: Datacenter → Storage → `local` → Edit → add **Backup** under Content.

---

## Step 2 — Fix the Package Repositories

**Where:** pve → **Updates** → **Repositories**

1. Select the **ceph … enterprise** row → **Disable**
2. Select the **pve-enterprise** row → **Disable**
3. **Add** → choose **No-Subscription** → **Add**

The status should change to "You get updates for Proxmox VE". The remaining "no-subscription repository is not recommended for production" warning is normal for a home lab.

**Why:** A fresh Proxmox install points at the **enterprise** repos, which require a paid subscription. Without one, every update fails. That's why my server hadn't updated in months. The no-subscription repo is Proxmox's official free update source.

---

## Step 3 — Update the Host

**Where:** pve → **Updates** → **Refresh** (wait for TASK OK) → **Upgrade** → type `Y`

Or from the shell:

```bash
apt update && apt full-upgrade
```

**Why:** Nine months of missed security fixes and bug fixes.

---

## Step 4 — Reboot the Node

1. Shut down the VM first: **100** → **Shutdown**
2. Then **pve** → **Reboot** (top right)

> ⚠️ Click **Reboot**, not **Shutdown**. Shutdown powers the machine off completely, and on a headless server you'd have to walk over and press the power button.

Verify in **pve → Shell**:

```bash
uname -r      # new kernel, e.g. 7.0.14-36-pve
pveversion    # e.g. pve-manager/9.3.1 (running kernel: 7.0.14-36-pve)
```

**Why:** A new kernel only loads after a reboot. Until then the old, unpatched kernel keeps running.

> **Tip:** Run these in the **Proxmox** shell (`root@pve`), not inside the VM (`user@<HOSTNAME>`). `pveversion` doesn't exist inside Ubuntu.

---

## Step 5 — Update the Ubuntu VM

Start the VM, then SSH in (or use **100 → Console**):

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

After the reboot, the login banner should say **0 updates can be applied immediately**.

**Why:** The VM is a separate OS. Updating Proxmox does nothing for the software inside it.

---

## Step 6 — Turn On Two-Factor Login for root

**Where:** Datacenter → Permissions → **Two Factor**

1. **Add** → **TOTP** → User `root@pam` → scan the QR code with an authenticator app → enter the 6-digit code → **Add**
2. **Add** → **Recovery Keys** → User `root@pam` → **Add**
3. **Write the recovery keys on paper.** Don't store them on the server or in this repo.
4. Log out and back in to test.

**Why:** root controls everything. With 2FA, a stolen password isn't enough. Recovery keys are single-use backup codes for when the phone is lost. You get 10 so one emergency doesn't use them all up.

> **Locked out?** Log in at the server's physical console (no 2FA there) and run:
> ```bash
> pveum user tfa delete root@pam
> ```

---

## Step 7 — Schedule Weekly Backups

**Where:** Datacenter → **Backup** → **Add**

| Setting | Value |
|---|---|
| Node | pve |
| Storage | `local` |
| Schedule | `sun 01:00` |
| Selection mode | Include selected VMs → ✅ 100 |
| Mode | Snapshot |
| Retention tab | Keep Last = 3 |

**Why:** Manual backups get forgotten. Snapshot mode backs up while the VM keeps running. Keeping only the last 3 stops backups from filling the disk.

---

## Step 8 — Check Disk Health

**Where:** pve → **Disks**

Look at the **S.M.A.R.T.** column. Mine shows **PASSED**. Wearout shows `N/A` because it's a spinning HDD, not an SSD.

Red flags: S.M.A.R.T. **FAILED**, or reallocated/pending sectors above 0 (click the disk → **Show S.M.A.R.T. values**).

**Why:** Everything, including the backups, lives on one 1TB drive. If it dies, everything is gone.

---

## Monthly Routine

- [ ] pve → Updates → Refresh → Upgrade
- [ ] Check Task History for failed backups
- [ ] Check Disks → S.M.A.R.T.
- [ ] Inside the VM: `sudo apt update && sudo apt upgrade -y`

---

## Next Step

→ [Expand the file share storage](./storage-expansion.md)
