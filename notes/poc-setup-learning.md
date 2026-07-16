# POC It NOW — Learning setup (Mohana Priya)

**Goal:** Short-lived POC VM for **Kubernetes + Microservices + AI Agent labs** (Jenkins MCP, SSH, agent triage).
**Platform:** [POC catalog](https://ilvrace2poc.ilvrace2.corp.amdocs.com/catalog/#/consume/library)
**Source README:** [courses/poc_it_now_platform](https://gitlab.corp.amdocs.com/courses/poc_it_now_platform)
**Reference:** Swaraj's setup — `Downloads/poc-setup-learning (1).md`

---

## My status

| Step | Status | Notes |
|------|:------:|-------|
| Join `CorporateLDDockerKuberneteslearninggroup` (`*LearningKubernetes`) | ✅ | Joined 2026-07-15 |
| Join `CorporateLDMicroserviceslearninggroup` (`*LearningMicroservices`) | ✅ | Joined 2026-07-15 |
| Log off / log back in (Windows) | ⏳ | Do at least once post-approval |
| LDAP sync → vRA access | ⏳ | Test 2026-07-16 |
| Laptop prep: SSH key + base64 + Git | ✅ | Done 2026-07-16 (ed25519 + base64 + git config) |
| GitHub PAT + repos scaffolded | ⏳ | Repos: `Mohana412/Devops_Learning`, `Mohana412/ai-agentic-learning` |
| Request POC VM from vRA (`OD_k8s_generic`) | ⏳ | Phase C |
| First login + genproxy/certs on VM | ⏳ | Phase D |
| Clone GitHub repos on VM | ⏳ | Phase D |

---

## Phase B — Laptop prep (do NOW while LDAP syncs)

### B1. Verify tools

```powershell
git --version                      # need Git for Windows: https://git-scm.com/download/win
Get-Command ssh | Select Source    # Windows built-in OpenSSH is fine
```

### B2. Generate SSH key (ed25519)

```powershell
# Skip if $env:USERPROFILE\.ssh\id_ed25519 already exists
ssh-keygen -t ed25519 -C "your.email@amdocs.com" -f "$env:USERPROFILE\.ssh\id_ed25519"
```

### B3. Base64-encode public key (paste into vRA later)

```powershell
$pub = (Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" -Raw).TrimEnd("`r","`n")
$b64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($pub))
$b64 | Set-Content "$env:USERPROFILE\learning\poc-ssh-key-base64.txt" -NoNewline
$b64 | Set-Clipboard
"Base64 pubkey copied to clipboard + saved to $env:USERPROFILE\learning\poc-ssh-key-base64.txt"
```

### B4. Git identity

```powershell
git config --global user.name  "Your Full Name"
git config --global user.email "your.email@amdocs.com"
git config --global credential.helper manager
git config --global init.defaultBranch main
```

### B5. GitHub Personal Access Token

Browser: GitHub → Settings → Developer settings → Personal access tokens → **Tokens (classic)** → Generate new (classic).
Scopes: `repo`, `workflow`. Expiration: 90 days. **Copy the token** — you won't see it again.

### B6. Create your own learning repos

**On GitHub (browser):** create two empty repos under your account:

- `Devops_Learning`  — private or public, no README (we'll add one)
- `ai-agentic-learning` — same

**On laptop (PowerShell):** initialize the local workspace and push initial commits.

```powershell
$MyGH = "Mohana412"
$Root = "$env:USERPROFILE\learning"
New-Item -ItemType Directory -Force -Path $Root | Out-Null
Set-Location $Root

# Devops_Learning skeleton
New-Item -ItemType Directory -Force -Path "$Root\Devops_Learning\Docker","$Root\Devops_Learning\Kubernetes","$Root\Devops_Learning\AWS" | Out-Null
Set-Content "$Root\Devops_Learning\README.md" "# Devops_Learning`n`nDocker / Kubernetes / AWS hands-on labs on POC VM.`n"
Set-Content "$Root\Devops_Learning\.gitignore" "*.log`n.env`nid_rsa_*`n*.ppk`n"
Set-Location "$Root\Devops_Learning"
git init
git add .
git commit -m "chore: scaffold Devops_Learning"
git branch -M main
git remote add origin "https://github.com/$MyGH/Devops_Learning.git"
git push -u origin main

# ai-agentic-learning skeleton
Set-Location $Root
New-Item -ItemType Directory -Force -Path "$Root\ai-agentic-learning\notes" | Out-Null
Set-Content "$Root\ai-agentic-learning\README.md" "# ai-agentic-learning`n`nNotes, prompts, book labs for AI agents (MCP, triage, etc.).`n"
Set-Content "$Root\ai-agentic-learning\BOOK_STUDY_PLAN.md" "# Book study plan`n`n- [ ] Ch. 1`n"
Set-Content "$Root\ai-agentic-learning\PROMPTS.md" "# Prompts`n"
Set-Content "$Root\ai-agentic-learning\.gitignore" "mcp.json`n.env`n*.log`n"
Copy-Item "$Root\poc-setup-learning.md" "$Root\ai-agentic-learning\notes\poc-setup-learning.md"
Set-Location "$Root\ai-agentic-learning"
git init
git add .
git commit -m "chore: scaffold ai-agentic-learning"
git branch -M main
git remote add origin "https://github.com/$MyGH/ai-agentic-learning.git"
git push -u origin main
```

First `git push` will prompt for GitHub username + PAT (see B5). Windows Credential Manager remembers it after that.

---

## Phase C — Request POC VM (after LDAP sync works)

1. Connect **F5 Access** VPN.
2. Open [vRA catalog](https://ilvrace2poc.ilvrace2.corp.amdocs.com/catalog/#/consume/library).
3. Choose **`OD_k8s_generic`** → **Request**.
4. In `amdocs.gugent.ssh_key` — paste the base64 blob from `poc-ssh-key-base64.txt`.
5. Submit. If the Submit button is hidden: Tab a few times, or try Chrome Canary.
6. Email arrives with hostname (e.g. `ilcepocXXX`), IP, and `id_rsa_<hostname>` — **save the private key locally, not in git**.

Recommended save location for the emailed private key:

```
$env:USERPROFILE\.ssh\id_rsa_<hostname>
```

Then fix perms so OpenSSH accepts it:

```powershell
$k = "$env:USERPROFILE\.ssh\id_rsa_ilcepocXXX"    # <-- edit
icacls $k /inheritance:r
icacls $k /grant:r "$($env:USERNAME):(R)"
icacls $k /remove "Users" "Authenticated Users" "Everyone" 2>$null
```

Connect from PowerShell:

```powershell
ssh -i $env:USERPROFILE\.ssh\id_rsa_ilcepocXXX root@ilcepocXXX
```

---

## Phase D — VM Day-1 setup (on the VM)

```bash
# Genproxy
source <(curl -ksS https://gitlab.corp.amdocs.com/ansible-roles/image-template/raw/master/files/profile_proxy.sh)
proxy install
proxy on

# Amdocs CA (RHEL)
wget -q --no-check-certificate https://gitlab.corp.amdocs.com/ansible-roles/setup-os-repositories-and-ca/-/raw/master/files/ca/FullAmdocsCA.crt -O - \
  | sudo tee /etc/pki/ca-trust/source/anchors/FullAmdocsCA.crt >/dev/null
sudo /bin/update-ca-trust

# Verify
kubectl get nodes
kubectl get pods -A
docker ps
```

### Clone repos on VM

```bash
proxy on
mkdir -p /storage/pasinibp && cd /storage/pasinibp

git config --global user.name  "Your Full Name"
git config --global user.email "your.email@amdocs.com"
git config --global credential.helper store

git clone https://github.com/YOUR_GITHUB_USERNAME/Devops_Learning.git
git clone https://github.com/YOUR_GITHUB_USERNAME/ai-agentic-learning.git
ls -la
```

First `git push` from VM → username = your GitHub handle, password = PAT.

---

## My VM details (fill after provisioning)

| Field | Value |
|-------|-------|
| Deployment | **OD_k8s_advanced-22123559** |
| Hostname | _(pending — from email)_ |
| IP | _(pending — from email)_ |
| Template | OD_k8s_advanced (RH9.4, 50GB image) |
| Request date | 2026-07-16 |
| Expiry | ~30 days |
| SSH key file | `id_rsa_<hostname>` (save to `C:\Users\pasinibp\.ssh\`) |
| Workspace | `/storage/pasinibp` |

---

## Learning path (same as Swaraj's)

| Week | POC activity | Repo |
|------|--------------|------|
| 1 | k8s basics — pods, services, ingress | [kubernetes_crash_course](https://gitlab.corp.amdocs.com/courses/kubernetes_crash_course/) |
| 2 | Deploy 2–3 microservices + service mesh intro | [devops_crash_course](https://gitlab.corp.amdocs.com/courses/devops_crash_course/) |
| 3 | Helm chart for sample app | [helm_crash_course](https://gitlab.corp.amdocs.com/courses/helm_crash_course/) |
| 4 | Optional: Jenkins on k8s for MCP agent triage lab | — |

---

## Rules (from platform README)

- No licensed SW (no Oracle DB) — use OpenJDK, MariaDB, etc.
- No backup — keep everything in GitLab/GitHub.
- 30-day expiry — extend only if actively used.
- Own only your VM, don't touch others'.
- Mandatory RH upgrades every ~3 months.

---

## Troubleshooting quick-refs

| Problem | Fix |
|---------|-----|
| Workspace ONE "Access Denied" < 24h after DL approval | Normal — LDAP still syncing. Retry tomorrow. |
| Still denied after 24h | Email `*IT CESUPPORT` and `*ITBTGCloudOpsDelivery` with Group Manager Accepted screenshots. |
| Login | Domain: `corp.amdocs.com` · Username: short NTNET alias (`pasinibp`) |
| VPN | F5 Access must be connected before opening vRA |
| Submit button missing | Tab key / Chrome Canary |
| Cannot SSH | Use IP from email; Power OFF then ON in vRA |
| Friendly help | `*DCC TECH-CC POCITNOW` — DCCTECHCCPOCITNOW@int.amdocs.com |

### Email template — vRA still denied after 24h

**To:** `*IT CESUPPORT`, `*ITBTGCloudOpsDelivery`
**Subject:** POC It NOW vRA access — Access Denied after DL approval

```
Hi,

I need access to the POC It NOW vRA catalog:
https://ilvrace2poc.ilvrace2.corp.amdocs.com/catalog/#/consume/library

After signing in via Workspace ONE (corp.amdocs.com) with NTNET alias [pasinibp],
User: Mohana Priya Pasinibilli
I get: "Access Denied - You do not have access to this service."

Group Manager shows both learning DLs Accepted:
- CorporateLDDockerKuberneteslearninggroup
- CorporateLDMicroserviceslearninggroup

I restarted my laptop after approval. Please verify my LDAP/vRA entitlements.

Thanks,
[Your name]
```

---

## Never commit

- SSH private keys (`id_rsa_*`, `id_ed25519`)
- VM passwords
- `mcp.json` with tokens
- `.env` files
