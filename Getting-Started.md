# Installation and Deployment Guide

This guide explains every available method for installing and running **mydylms-client**. Both beginners and advanced users can follow it easily.

---

## Overview

The client can be used in several ways:

- [**Prebuilt Releases**](#prebuilt-releases) – Easiest option for **Windows**, **Linux**, **macOS**
- [**Running From Source**](#running-from-source) – For developers and contributors
- [**Build From Source**](#building-from-source) – For users who want to generate their **own distributable build**.
- [**Docker Deployment**](#docker-deployment) – Portable, isolated, or production-like environments
- [**One-Click Hosting (Render)**](#one-click-deployment-render) – Fast deployment without managing servers

Releases are be available for **Windows**, **Linux**, and **macOS**.

---

## Prebuilt Releases

Prebuilt binaries let you run the client instantly without installing compilers, runtimes, or dependencies.

<a href="https://github.com/viraj-sh/mydylms-client/releases/latest" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/Windows_(.exe)-x64-blue?style=flat-square" alt="Windows (.exe)">
</a>

<a href="https://github.com/viraj-sh/mydylms-client/releases/latest" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/Linux_-x86__64-orange?style=flat-square" alt="Linux (.tar.gz)">
</a>

<a href="https://github.com/viraj-sh/mydylms-client/releases/latest" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/macOS-arm64-lightgrey?style=flat-square" alt="macOS (.zip)">
</a>


- **Windows (x64)** – `.exe` file
- **Linux (x86_64)** – script
- **macOS (arm64)** – script

<details>
<summary>Instructions per OS</summary>

**Windows**

- Download [`mydylms-client-win-x64.exe`](https://github.com/viraj-sh/mydylms-client/releases/latest)
- Double-click to run
- If SmartScreen appears, choose _More Info → Run Anyway_
- Client automatically starts server and logs in terminal

### **Linux**

* Download the Linux executable:
  [`mydylms-client-linux-x86_64`](https://github.com/viraj-sh/mydylms-client/releases/latest)

* Make it executable and run:

```bash
chmod +x mydylms-client-linux-x86_64
./mydylms-client-linux-x86_64
```

### **macOS**

* Download the macOS executable:
  [`mydylms-client-macos-arm64`](https://github.com/viraj-sh/mydylms-client/releases/latest)

* If macOS blocks it, allow it in:
  **System Settings → Privacy & Security → Allow Anyway**

* Run it normally (double-click or from terminal):

```bash
chmod +x mydylms-client-macos-arm64
./mydylms-client-macos-arm64
```

</details>

---

## Running From Source

For developers or contributors who want to modify the client.


```bash
git clone https://github.com/viraj-sh/mydylms-client
cd mydylms-client

python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate   # macOS/Linux

pip install --upgrade pip
pip install -r requirements/base.txt

python app.py
```

---

## Building From Source

For users who want to generate their **own distributable build** (same as the releases provided).

```bash
git clone https://github.com/viraj-sh/mydylms-client
cd mydylms-client

# Create virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux

# Install dependencies
pip install --upgrade pip
pip install -r requirements/dev.txt

# Build the client using the spec file
pyinstaller specs/win_x64.spec # for windows
pyinstaller specs/macos_arm64.spec # for macOS

# Final build output will appear in:
#   dist/mydylms-client/
```

---

## Docker Deployment

Run the client in a consistent environment on any OS.
<details>

<summary>1. Using Prebuilt Image (Docker Hub)</summary>

    docker pull virajsh/mydylms-client:latest
    docker run -p 8000:8000 virajsh/mydylms-client:latest


* Backend & frontend start automatically
* App available at **[http://localhost:8000](http://localhost:8000)**
</details>

<details>

<summary>2. Build the Image Yourself (From Source)</summary>

Clone the repository and build locally:

    git clone https://github.com/viraj-sh/mydylms-client.git
    cd mydylms-client
    docker build -t mydylms-client .
    docker run -p 8000:8000 mydylms-client


</details>

<details>

<summary>3. Using Docker Compose (Works With Either Local or Hub Image)</summary>

You can use the `docker-compose.yaml` provided in the repo root.

#### **Using the prebuilt image (default in compose file):**


    docker compose up


#### **Using your locally built image:**


    docker build -t mydylms-client .
    docker compose up


(Compose will pick up the local image automatically if the names match.)

</details>

---

## One-Click Deployment (Render)

1. Click the **Deploy to Render** button:

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/viraj-sh/mydylms-client)

2. Render detects the app and configures deployment
3. After the build, your client is online

---

## Available Services

- **Frontend:** [http://localhost:8000](http://localhost:8000)
- **MCP Server:** [http://localhost:8000/mcp](http://localhost:8000/mcp)
- **API Server:** [http://127.0.0.1:8000/api](http://127.0.0.1:8000/api)
- **API Docs:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## Troubleshooting

<details>
<summary>Port Already in Use</summary>

- Close the app using port 8000, **or**
- Run client on another port:

```bash
mydylms-client --port 9000
```

</details>

<details>
<summary>macOS / Windows Blocking the App</summary>

- Windows: _More Info → Run Anyway_
- macOS: **System Settings → Privacy & Security → Allow**

</details>

<details>
<summary>Docker Issues</summary>

Clean caches and rebuild:

```bash
docker system prune -af
```

</details>
