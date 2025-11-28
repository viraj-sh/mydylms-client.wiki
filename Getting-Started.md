# Installation and Deployment Guide

This guide explains every available method for installing and running **mydylms-client**. Both beginners and advanced users can follow it easily.

---

## Overview

The client can be used in several ways:

- [**Prebuilt Releases**](#prebuilt-releases) – Easiest option for **Windows**, **Linux**, **macOS**
- [**Build From Source**](#building-from-source) – For developers and contributors
- [**Docker Deployment**](#docker-deployment) – Portable, isolated, or production-like environments
- [**One-Click Hosting (Render)**](#one-click-deployment-render) – Fast deployment without managing servers

Releases will be available for **Windows**, **Linux**, and **macOS**.

---

## Prebuilt Releases

Prebuilt binaries let you run the client instantly without installing compilers, runtimes, or dependencies.

[![Windows (.exe)](<https://img.shields.io/badge/Windows_(.exe)-x64-blue?style=flat-square>)](https://github.com/viraj-sh/mydylms-client/releases/download/latest/mydylms-client.exe)
[![Linux (.tar.gz)](<https://img.shields.io/badge/Linux_(.tar.gz)-x86__64-orange?style=flat-square>)](https://github.com/viraj-sh/mydylms-client/releases/latest/download/mydylms-client-linux.tar.gz)
[![macOS (.zip)](<https://img.shields.io/badge/macOS_(.zip)-arm64-lightgrey?style=flat-square>)](https://github.com/viraj-sh/mydylms-client/releases/latest/download/mydylms-client-macos.zip)

- **Windows (x64)** – `.exe` file
- **Linux (x86_64)** – `.tar.gz` archive
- **macOS (arm64)** – `.zip` archive

<details>
<summary>Instructions per OS</summary>

**Windows**

- Download [`mydylms-client.exe`](https://github.com/viraj-sh/mydylms-client/releases/latest)
- Double-click to run
- If SmartScreen appears, choose _More Info → Run Anyway_
- Client automatically starts server and logs in terminal

**Linux**

- Download [`mydylms-client-linux.tar.gz`](https://github.com/viraj-sh/mydylms-client/releases/latest)
- Extract and run:

```bash
tar -xvzf mydylms-client-linux.tar.gz
chmod +x mydylms-client
./mydylms-client
```

**macOS**

- Download [`mydylms-client-macos.zip`](https://github.com/viraj-sh/mydylms-client/releases/latest)
- Extract archive
- If blocked, allow in **System Settings → Privacy & Security**
- Run normally

</details>

---

## Building From Source

For developers or contributors who want to modify the client.

<details>
<summary>Step-by-step</summary>

```bash
git clone https://github.com/viraj-sh/mydylms-client
cd mydylms-client

python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate   # macOS/Linux

pip install --upgrade pip
pip install -r requirements.txt

python app.py
```

</details>

---

## Docker Deployment

Run the client in a consistent environment on any OS.

<details>
<summary>Commands</summary>

```bash
docker pull virajsh/mydylms-client:latest
docker run -p 8000:8000 virajsh/mydylms-client
```

</details>

- Backend and frontend start automatically
- All endpoints exposed via port 8000

---

## One-Click Deployment (Render)

1. Click the **Deploy to Render** button:

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=viraj-sh/mydylms-client)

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
