# 🐾 Openclaw Setup & Guide

**Openclaw** is not an AI model itself. Instead, it is a **powerful orchestration layer** or **message queue** that communicates with large language models (LLMs) like ChatGPT, DeepSeek, or Google Gemini in a **structured and predictable way**. It can also integrate with external services such as Google Drive, Gmail, Telegram, etc.

> ⚠️ **Important:** Do **not** run Openclaw on your main computer. Use a **VPS (Virtual Private Server)** to ensure security and reliability.

---

## 🔗 Resources

* **Tutorial Video:** [Openclaw Setup](https://youtu.be/tnsrnsy_Lus)
* **Official Docs:** [Openclaw Docs](https://openclaw.ai/)

---

## 📌 Why Use Openclaw?

* Centralized control over multiple AI services.
* Structured automation instead of random AI responses.
* Can connect to multiple services like Gmail, Google Drive, Telegram, etc.
* Easier to run and manage remotely on a VPS.
* Secure, when combined with VPN and firewall configurations.

---

## 🛠 VPS Setup Guide

**Goal:** Set up a secure server to host Openclaw.

### 1️⃣ Create a VPS

* Choose a lightweight VPS (e.g., Debian, Ubuntu)
* Recommended specs: 1–2 vCPU, 2GB RAM
* Use a **data center close to your location** for lower latency

---

### 2️⃣ Connect via SSH

```bash
ssh root@<VPS_PUBLIC_IP>
```

* Update system packages:

```bash
sudo apt update && sudo apt upgrade -y
```

> **Why:** Keeping the system updated fixes security vulnerabilities and ensures all tools run smoothly.

---

## 🔒 Setup VPN with Tailscale

### Why Tailscale?

By default, your VPS is accessible from the internet. Anyone who knows the IP can:

* Ping your server
* Attempt a DDoS attack
* Try to brute-force SSH or exploit vulnerabilities

**Solution:** Tailscale sets up a **secure private network**, so only your authorized devices can connect.

### Steps

1. Install Tailscale on your VPS:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
```

2. Authenticate your VPS:

```bash
sudo tailscale up --ssh
```

* Paste the URL generated (e.g., `https://login.tailscale.com/...`) in your browser
* Log in with your Google account
* Complete the setup

3. Install Tailscale on your **local machine** too:

```bash
sudo tailscale up
```

* Approve the VPS device in Tailscale dashboard
* Check connected devices:

```bash
tailscale status
```

> ✅ **Real-world use case:** Your VPS can now host Openclaw, and only **your laptop** can SSH into it. If someone tries from outside, they’re blocked.

---

## 👤 Create a New Linux User for Security

Running Openclaw as **root** is unsafe. Let’s create a dedicated user:

1. Edit SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Set the following:

```
ListenAddress <TAILSCALE_IP>
PasswordAuthentication no
PermitRootLogin no
```

2. Create a new user:

```bash
sudo adduser <USERNAME>
sudo usermod -aG sudo <USERNAME>
```

3. Restart SSH:

```bash
sudo systemctl restart ssh
```

4. Test connection:

```bash
ssh <USERNAME>@<TAILSCALE_IP>
```

> **Why:**
>
> * Only allows connections via Tailscale IP
> * Disables root login and password authentication
> * Strong layer of security

> ⚠️ If Tailscale is stopped, SSH connection will fail, which protects your server.

---

## 🐾 Openclaw Installation

1. Install Openclaw:

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
# or via npm
npm i -g openclaw
```

2. Initialize Openclaw:

```bash
openclaw onboard
openclaw tui
```

3. Setup Clean Workspace (Optional Cleanup):

```bash
rm -rf ~/.openclaw/openclaw.json
rm -rf ~/.openclaw/agents/main/sessions
rm -rf ~/.openclaw/workspace
```

4. Set gateway mode:

```bash
openclaw config set gateway.mode local
```

5. Authenticate with AI provider (example Gemini):

```bash
openclaw onboard
# choose manual -> local gateway -> Gemini auth provider
```

---

### ✅ Openclaw Setup Summary (Example)

```
Setup completed: <DATE>
User: <USERNAME>
Host: <HOSTNAME>

CONFIGURATION
-------------
Mode: Local gateway
Workspace: /home/<USERNAME>/.openclaw/workspace
Model: Google Gemini 3 Pro
Gateway: Running on 127.0.0.1:18789 with token auth
Auth token: <PLACEHOLDER>

CHANNELS
--------
Telegram: Configured (bot token: <PLACEHOLDER>)
DM policy: Pairing mode

SERVICES
--------
Systemd service installed
Runtime: Node

HOOKS ENABLED
-------------
- boot-md
- bootstrap-extra-files
- command-logger
- session-memory

ACCESS
------
Web UI: http://127.0.0.1:18789/#token=<PLACEHOLDER>
Remote access: ssh -N -L 18789:127.0.0.1:18789 <USERNAME>@<TAILSCALE_IP>
```

---

## 🔐 Security Configurations

### 1️⃣ Firewall

* Allow Tailscale UDP port (e.g., `41641`)
* Outbound: Allow all UDP

> **Why:** Ensures only Tailscale traffic can reach your server.

### 2️⃣ Openclaw Gateway

* Connect via Tailscale:

```bash
ssh -N -L 18789:127.0.0.1:18789 <USERNAME>@<TAILSCALE_IP>
```

* Open browser: `http://127.0.0.1:18789`
* Retrieve token:

```bash
grep -n '"token"' ~/.openclaw/openclaw.json
```

* Connect to gateway using:

```
http://127.0.0.1:18789/?token=<PLACEHOLDER>
```

---

## ⚙️ Openclaw Configuration

```bash
openclaw configure
```

* Set up channels, AI model, memory, and hooks
* Approve Telegram bot pairing:

```bash
openclaw pairing approve telegram <PAIRING_CODE>
```

---

## 🌐 Why Each Step Matters

| Step             | Purpose                                            |
| ---------------- | -------------------------------------------------- |
| VPS setup        | Isolate Openclaw from main computer, better uptime |
| Tailscale VPN    | Secures server from unauthorized access            |
| New Linux user   | Prevent root exploits                              |
| SSH config       | Allow only VPN connections, disable passwords      |
| Firewall         | Restrict unwanted traffic                          |
| Openclaw setup   | Connect LLMs safely and manage channels            |
| Telegram pairing | Secure communication with external services        |
| Clean workspace  | Avoid corrupted sessions or configs                |

---

## 💡 Real-World Use Cases

1. **AI Automation:** Automate emails, file organization, and content generation.
2. **Secure Bot Deployment:** Run Telegram bots without exposing your main PC.
3. **AI Orchestration:** Combine multiple LLMs for workflow tasks (Gemini + ChatGPT).
4. **Remote AI Services:** Connect Openclaw to cloud apps while restricting access via VPN.

---

## 🧰 Best Practices for Security

* Always run behind **VPN + firewall**
* Avoid using root account
* Regularly clean and backup `~/.openclaw` workspace
* Rotate AI tokens if leaked
* Monitor Tailscale and SSH logs

---

✅ With this setup, Openclaw runs securely, can integrate multiple AI services, and is isolated from your main computer while allowing remote management via VPN.

---

