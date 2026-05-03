# Claude Code in Podman (macOS) — Secure Setup
## 🎯 Goal

Run Claude Code in an isolated container with:

- read-only access to your project
- a separate directory for results
- no direct access to the host system
## 📦 Requirements
- macOS
- Homebrew
- Podman

Install Podman:
```bash
brew install podman
```
---

## 🧱 1. Create containers directory
```bash
mkdir -p ~/containers/claude-code
cd ~/containers/claude-code
```
---
## 🐳 2. Dockerfile
Create a `Dockerfile`:
```bash
vim Dockerfile
```
Paste:
```Dockerfile
FROM node:22-slim

RUN apt-get update \
    && apt-get install -y git ripgrep ca-certificates \
    && npm install -g @anthropic-ai/claude-code \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m user

RUN mkdir -p /workspace \
    && chown -R user:user /workspace \
    && chown -R user:user /home/user

ENV HOME=/home/user

USER user

WORKDIR /workspace

CMD ["claude"]
```
---
## 🧠 3. Initialize Podman
```bash
podman machine init
podman machine start
```
Check status:
```bash
podman machine list
```
---
## 🔨 4. Build the image
```bash
podman build -t claude-code-lite .
```
---
## 📁 5. Prepare results directory
```bash
mkdir -p ~/containers/claude-code/claude-result
```
---
## 🚀 6. Run the container
```bash
podman run -it --rm \
  -v claude-home:/home/user \
  -v "/PATH/TO/YOUR/PROJECT:/workspace/project:ro" \
  -v "$HOME/containers/claude-code/claude-result:/workspace/claude-result" \
  claude-code-lite bash
```
Example of a path to your project:
```bash
-v "/Users/user/PhpStorm/project_folder:/workspace/project:ro"
```
---

## 🧪 7. Verify inside the container
```bash
whoami
```
Expected:
```
user
```
Check structure:
```bash
ls /workspace
```
Expected:
```
project
claude-result
```
---
## 🔐 Verify read-only access
```bash
touch /workspace/project/test.txt
```
You should get an error.
---
## ▶️ 8. Run Claude Code
```bash
claude
```
And follow the instructions for first login.

---

## 💡 Recommended first prompt

```
Analyze the project in /workspace/project.
Do NOT modify it.
Write all results, patches, and diffs into /workspace/claude-result.
```

---

## 🔁 Re-run later

```bash
podman machine start

podman run -it --rm \
  -v claude-home:/home/user \
  -v "/PATH/TO/YOUR/PROJECT:/workspace/project:ro" \
  -v "$HOME/containers/claude-code/claude-result:/workspace/claude-result" \
  claude-code-lite bash
```
---
## 🧭 Useful commands
Remove image:
```bash
podman rmi claude-code-lite
```
Remove volumes:
```bash
podman volume rm claude-home claude-work
```
List containers:
```bash
podman ps -a
```
---

