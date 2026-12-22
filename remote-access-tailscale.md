# Remote Access with Tailscale

How I reach my Samba file share from my laptop and phone when I'm **not** on my home network, without opening any ports on my router.

---

## Why Tailscale (and Not Port Forwarding)

**Don't** port-forward Samba (port 445) on your router. SMB exposed to the internet gets attacked constantly.

Tailscale builds a private, encrypted network between your own devices:

- Each device gets a private `100.x.x.x` address.
- Devices connect **directly** to each other through an encrypted tunnel (WireGuard).
- Tailscale's servers only help devices find each other and check your login. Your files don't go through Tailscale.
- Anyone in between (ISP, café Wi-Fi, cell carrier) sees only scrambled data.
- No router ports are opened. Each device connects **outward** first.

---

## Step 1 — Create an Account

Sign up at [tailscale.com](https://tailscale.com) with Google or Microsoft. The free plan is enough.

---

## Step 2 — Install on the Ubuntu VM

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

`tailscale up` prints a login link. Open it in a browser and approve the device.

Get the VM's Tailscale address:

```bash
tailscale ip -4
```

> ⚠️ If a purple **"Daemons using outdated libraries"** screen appears and freezes over SSH, see [lessons learned](./lessons-learned.md).

---

## Step 3 — Disable Key Expiry for the Server

[Admin console](https://login.tailscale.com/admin/machines) → your server (`<HOSTNAME>`) → **⋯** → **Disable key expiry**

**Why:** Otherwise the server gets logged out after about 6 months and remote access silently stops.

---

## Step 4 — Install on Your Devices

**Windows:** download from [tailscale.com/download](https://tailscale.com/download), install, and sign in with the same account.

**Phone:** install the Tailscale app, sign in, and toggle it **Connected**.

---

## Step 5 — Connect to the Share

**Windows (File Explorer):**

```
\\<HOSTNAME>\<SHARE>
```

or `\\<TAILSCALE-IP>\<SHARE>` if the name doesn't resolve.

**Android (CX File Explorer):**

**Network** tab → **New location** → **Remote** → **SMB**

| Field | Value |
|---|---|
| Host | `<TAILSCALE-IP>` (the `100.x.x.x` address) |
| Port | 445 |
| Username / Password | your Samba login |
| Anonymous | off |

---

## Step 6 — Test from Outside

Turn off Wi-Fi and use mobile data or a phone hotspot. Open the share. If the files load, it works. ✅

---

## Quick Reference

| Where you are | What you need |
|---|---|
| At home | Nothing extra. Use `\\<HOSTNAME>\<SHARE>` |
| Away | Tailscale **on** + `<TAILSCALE-IP>` + Samba login |
| New device | Install Tailscale, sign in with the same account |

**Speed:** away from home you're limited by your **home internet upload speed**. Check that connections are direct, not relayed:

```bash
tailscale status
```

---

## Keeping It Private

- Turn on 2FA for the Google/Microsoft account you sign in to Tailscale with. It's the master key.
- Admin console → **Settings** → **Device approval** → on
- Review **Machines** now and then and remove anything you don't recognize.
- Use a strong Samba password: `sudo smbpasswd <your-user>`

---

## Next Step

→ [Harden the Ubuntu server](./server-hardening.md)
