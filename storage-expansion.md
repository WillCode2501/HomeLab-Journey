# Expanding the VM Disk (File Share)

How I grew my Samba network share from **15GB to 128GB** without reinstalling anything.

---

## The Situation

The Ubuntu VM shares a folder over the network with Samba. Windows sees it as `\\<HOSTNAME>\<SHARE>`.

Find where the share lives and how big it is:

```bash
grep -A3 "<SHARE>" /etc/samba/smb.conf   # shows: path = <SHARE-PATH>
df -h <SHARE-PATH>
```

```
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   15G  6.7G  7.3G  48% /
```

The share is on the VM's main disk, which was only 15GB. Meanwhile the Proxmox `local-lvm` storage was only 1.8% used.

---

## How the Layers Stack

To grow the space, each layer has to be grown **in this order**:

```
Proxmox virtual disk  (scsi0)
 └── Partition        (/dev/sda3)
      └── LVM PV + VG (ubuntu-vg)
           └── LVM LV (ubuntu-lv)
                └── Filesystem (ext4, mounted at /)
```

If you skip a layer, the extra space stays invisible.

---

## Step 1 — Check for Space Ubuntu Left Unused

```bash
sudo vgs
```

```
VG        #PV #LV #SN Attr   VSize   VFree
ubuntu-vg   1   1   0 wz--n- <30.00g 15.00g
```

The Ubuntu installer only used **half** the disk. 15GB was sitting unused (`VFree`). If you only need that much, skip to Step 3.

---

## Step 2 — Grow the Virtual Disk in Proxmox

**Where:** Left panel → **100 (ubuntu-server)** → **Hardware** → click **Hard Disk (scsi0)** → **Disk Action** → **Resize**

- Size increment: `100` (GB)
- Click **Resize disk**

No reboot needed.

---

## Step 3 — Grow It Inside Ubuntu

```bash
sudo growpart /dev/sda 3                                   # grow the partition
sudo pvresize /dev/sda3                                    # tell LVM the partition grew
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv     # grow the LV + filesystem
```

- `growpart` may say `NOCHANGE` if there's nothing to grow. That's fine.
- `-r` resizes the filesystem in the same step.
- `-l` is a lowercase **L**, not the number 1.

---

## Step 4 — Confirm

```bash
df -h <SHARE-PATH>
```

```
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv  128G  6.7G  116G   6% /
```

✅ 15GB → 128GB.

---

## Seeing the Size from Windows

A network **shortcut** in File Explorer always shows "0 bytes" in Properties. That's normal.

To see real free space, map it as a drive:

**This PC** → **⋯** → **Map network drive** → pick a letter → `\\<HOSTNAME>\<SHARE>` → ✅ Reconnect at sign-in → **Finish**

---

## Next Step

→ [Access the share from anywhere with Tailscale](./remote-access-tailscale.md)
