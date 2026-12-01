# **Project 000: GitHub Portfolio & Documentation Infrastructure Setup**

A standardized, privacy-first foundation for managing hardware, networking, embedded systems, and Edge AI projects from an MX Linux workstation. This repository establishes cryptographic SSH authentication, commit email privacy, a repeatable 3-stage documentation lifecycle, and a reusable repository blueprint for all future builds.

# **1\. Overview & Goal**

Before diving into hardware builds, Project 000 locks in the operational standards and version-control workflow that govern every subsequent project (`proj-001`, `proj-002`, etc.).

## **Key Deliverables**

* **GitHub Account & Repository Architecture:** Dedicated public portfolio repositories for shareable builds (`proj-XXX-<slug>`) alongside private repositories for sensitive internal infrastructure (such as home network segmentation).  
* **Cryptographic SSH Authentication:** Dedicated Ed25519 SSH keypair (`id_ed25519_github`) isolated via `~/.ssh/config` host rules so GitHub authentication stays cleanly separated from local lab SSH keys.  
* **Commit Email Privacy:** Configured Git to use GitHub's `@users.noreply.github.com` address with push protection enabled (`GH007`) so personal email addresses never enter public commit history.  
* **3-Stage Documentation Lifecycle:** A structured pipeline separating private lab scratchpads, sanitized staging drafts, and published GitHub repositories.  
* **Reusable Repository Blueprint:** Standardized directory structure and 6-part `README.md` template applied across all future projects.

# **2\. Environment & Toolchain**

| Category | Tool / Component | Specification / Role |
| :---- | :---- | :---- |
| **Workstation OS** | MX Linux | Primary Debian-based development workstation |
| **Version Control** | Git CLI | Local repository initialization, branching (`main`), and commit management |
| **Authentication** | OpenSSH (`Ed25519`) | Passwordless SSH key authentication (`~/.ssh/id_ed25519_github`) with 2FA enabled on GitHub |
| **Code Editor** | Visual Studio Code | Pre-configured local IDE for Markdown authoring, Git workflows, and remote SSH development |
| **Remote Hosting** | GitHub (`@rdeligio`) | Public portfolio repositories and private infrastructure repositories |
| **Staging & Records** | Cloud Drive Workspace | Partitioned into `internal/` (private lab logs), `external/` (public drafts), and `records/` (hardware inventory & receipts) |

# **3\. Architecture & Documentation Lifecycle**

Every project follows a **3-Stage Lifecycle** designed to prevent accidental exposure of local IP addresses, credentials, or personal notes while keeping public documentation reproducible:

```
[ Stage 1: Private Lab Notes (internal/) ]
   Raw terminal logs, hardware bin locations, local IPs, troubleshooting dumps
        │
        ▼  (Redact secrets & structure into 6-part blueprint)
[ Stage 2: Public Staging (external/project-XXX/) ]
   Sanitized README.md drafts, clean diagrams, placeholder variables
        │
        ▼  (git add / commit / push over SSH)
[ Stage 3: Published GitHub Repository (proj-XXX-<name>) ]
   Public portfolio repository (or private repo for internal home lab configs)
```

## **Standard Repository Directory Layout**

```
proj-XXX-<project-slug>/
├── .gitignore          # Excludes OS clutter, editor state, and secret keys/envs
├── README.md           # Standardized 6-part project documentation
├── docs/               # Architecture diagrams, wiring schematics, deep-dive guides
└── src/                # Scripts, firmware, or sanitized configuration templates
```

# **4\. Step-by-Step Setup Guide (MX Linux)**

## **Step 1: GitHub Account & Security Baseline**

1. Create a GitHub account (`@rdeligio`) and enable **Two-Factor Authentication (2FA)** via an authenticator app.  
2. Under **Settings \> Emails**, enable **Keep my email addresses private** and **Block command line pushes that expose my email**, and copy your `@users.noreply.github.com` address.  
3. Create a new **Public** repository (`proj-000-github-portfolio-setup`) without initializing a default README or `.gitignore` so the initial local push has a clean history.

## **Step 2: Configure Git Identity & Privacy Email**

```
sudo apt update && sudo apt install -y git openssh-client
git config --global user.name "Rafael Deligio"
git config --global user.email "<your-id>+rdeligio@users.noreply.github.com"
git config --global init.defaultBranch main
```

## **Step 3: Generate an Isolated Ed25519 SSH Key for GitHub**

Generate a dedicated keypair so GitHub credentials remain separate from local lab SSH keys:

```
ssh-keygen -t ed25519 -C "<your-id>+rdeligio@users.noreply.github.com" -f ~/.ssh/id_ed25519_github
```

Configure `~/.ssh/config` so SSH automatically routes `github.com` through this key:

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github
  IdentitiesOnly yes
```

Lock down permissions, load the key into `ssh-agent`, and copy the public key:

```
chmod 600 ~/.ssh/config
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_github
cat ~/.ssh/id_ed25519_github.pub
```

Add the public key under **GitHub \> Settings \> SSH and GPG keys \> New SSH key**, then verify the handshake:

```
ssh -T git@github.com
```

## **Step 4: Initialize Repository Structure & Push**

mkdir \-p \~/projects/proj-000-github-portfolio-setup && cd \~/projects/proj-000-github-portfolio-setup  
git init \-b main  
mkdir \-p docs src  
printf '.DS\_Store\\n.vscode/*\\n\!.vscode/settings.json\\n*.env\\n\*.pem\\n\*.key\\nid\_ed25519\*\\n' \> .gitignore

````
Stage, commit, and push to the remote repository:
```bash
git add README.md .gitignore
git commit -m "feat: initialize proj-000 repository structure"
git remote add origin git@github.com:rdeligio/proj-000-github-portfolio-setup.git
git push -u origin main
````

# **5\. Lessons Learned & Troubleshooting**

## **1\. Shell Commands Written Inside `~/.ssh/config`**

* **Symptom:** `ssh -T git@github.com` failed with `Bad configuration option: mkdir` / `cat` / `chmod`.  
* **Root Cause:** Shell commands (`mkdir`, `cat << 'EOF'`, `chmod`) were accidentally written into `~/.ssh/config` alongside the `Host` entries.  
* **Fix:** Backs up `~/.ssh/config`, strips all shell commands so only valid SSH directives (`Host`, `HostName`, `User`, `IdentityFile`, `IdentitiesOnly`) remain, and enforces `chmod 600 ~/.ssh/config`.

## **2\. Bash History Expansion on `!` When Generating `.gitignore`**

* **Symptom:** Running `printf "...!.vscode/settings.json..." > .gitignore` threw `bash: !.vscode/settings.json\n: event not found`.  
* **Root Cause:** In interactive Bash shells, double quotes (`"..."`) do not suppress `!` history expansion.  
* **Fix:** Always wrap strings containing `!` (such as negation rules in `.gitignore`) in **single quotes** (`'...'`).

## **3\. Push Rejected Due to Commit Email Privacy (`GH007`)**

* **Symptom:** `git push -u origin main` was rejected with `remote: error: GH007: Your push would publish a private email address.`  
* **Root Cause:** GitHub's email privacy protection blocks pushes if any unpushed commit in history contains a non-public email address.  
* **Fix:** Updated `git config --global user.email` to the `@users.noreply.github.com` address, amended the existing commit with `git commit --amend --reset-author --no-edit`, and re-pushed cleanly.

