# Installation and Deployment Guide

This guide explains every available method for installing and running **mydylms-client**. The explanations are written so that both beginners and advanced users can follow them with ease.

---

## Overview

The client can be used in three primary ways:

1. [**Prebuilt Releases**](#1-using-prebuilt-releases-recommended) – The easiest and recommended option for **Windows**, **Linux** and **MacOS**.
2. [**Build From Source**](#2-building-from-source) – Ideal for developers or contributors.
3. [**Docker Deployment**](#3-running-with-docker) – Best for portable, isolated, or production-like environments.
4. [**One-Click Hosting (Render)**](#4-deploying-on-render) – Fast deployment without managing servers.

Releases will be available for **Windows**, **Linux**, and **macOS**.

---

## 1. Using Prebuilt Releases (Recommended)

Prebuilt binaries allow you to run the client instantly without installing compilers, runtimes, or dependencies.

### What You Get

- A single executable or archive for your operating system.
- No setup required besides downloading and launching.
- Works offline once started.

### Available Platforms

[![Windows (.exe)](<https://img.shields.io/badge/Windows_(.exe)-x64-blue?style=flat-square>)](https://github.com/viraj-sh/mydylms-client/releases/download/latest/mydylms-client.exe)
[![Linux (.tar.gz)](<https://img.shields.io/badge/Linux_(.tar.gz)-x86__64-orange?style=flat-square>)](https://github.com/viraj-sh/mydylms-client/releases/latest/download/mydylms-client-linux.tar.gz)
[![macOS (.zip)](<https://img.shields.io/badge/macOS_(.zip)-arm64-lightgrey?style=flat-square>)](https://github.com/viraj-sh/mydylms-client/releases/latest/download/mydylms-client-macos.zip)

- **Windows (x64)** – .exe file
- **Linux (x86_64)** – .tar.gz archive
- **macOS (arm64)** – .zip archive

> These releases will all be available on the latest release page.

### How to Download and Run

#### **Windows**

1. Download [`mydylms-client.exe`](https://github.com/viraj-sh/mydylms-client/releases/latest) from the Releases section.
2. Double-click the file to run it.
3. If Windows Defender SmartScreen appears, choose _More Info → Run Anyway_ (this happens because the binary is unsigned).
4. Once running, the client will automatically start the server and show logs in the terminal.

#### **Linux**

1. Download the [`mydylms-client-linux.tar.gz`](https://github.com/viraj-sh/mydylms-client/releases/latest) file.
2. Extract it:

   ```bash
   tar -xvzf mydylms-client-linux.tar.gz
   ```

3. Make the file executable:

   ```bash
   chmod +x mydylms-client
   ```

4. Run the client:

   ```bash
   ./mydylms-client
   ```

#### **macOS**

1. Download [`mydylms-client-macos.zip`](https://github.com/viraj-sh/mydylms-client/releases/latest).
2. Extract by double-clicking the archive.
3. If macOS blocks the app:

   - Open **System Settings → Privacy & Security**
   - Allow the app to run

4. Run the application normally.

Once launched, the local server becomes available automatically. See **Available Services** below.

---

## 2. Building From Source (Without Docker)

This option is for developers or anyone who wants to modify the client.

### Requirements

- Git
- Python

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/viraj-sh/mydylms-client
   cd mydylms-client
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   venv\Scripts\activate   # Windows
   source venv/bin/activate   # macOS/Linux
   ```

3. **Install dependencies**

   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Run the client**

   ```bash
   python app.py
   ```

The app will start and all endpoints will be accessible automatically.

---

## 3. Running with Docker

Docker lets you run the client in a consistent environment on any supported OS.

### Requirements

- Docker Desktop or Docker Engine installed

### Pull & Run the Image

```bash
docker pull virajsh/mydylms-client:latest

docker run -p 8000:8000 virajsh/mydylms-client
```

### What Happens Internally

- Docker starts the backend server
- Serves the frontend
- Exposes all endpoints to your host machine through port 8000

This is ideal for deployments and servers.

---

## 4. Deploying on Render

Render allows cloud deployment without managing hardware.

### Steps

1. Click the **Deploy to Render** button.

   [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=viraj-sh/mydylms-client)

2. Render automatically detects the app and configures the deployment.
3. After the build completes, your client is available online.

---

## Available Services After Running the Client

### **Frontend**

This is the main user interface.

- Accessible at:
  [http://localhost:8000](http://localhost:8000)

### **MCP Server Endpoint**

All services start automatically when the executable or Docker container is launched.

- Used for integrations with clients that support MCP:
  [http://localhost:8000/mcp](http://localhost:8000/mcp)

### **API Server**

This is useful for testing routes and exploring API capabilities.

- Runs at:
  [http://127.0.0.1:8000/api](http://127.0.0.1:8000/api)

- The interactive API documentation is found at:
  [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## Troubleshooting

### **Port Already in Use**

If port **8000** is already being used by another application, the client will not start. You can:

- Close the application that is using the port, **or**
- Run the client on a different port:

```bash
mydylms-client --port 9000
```

### **macOS or Windows Blocking the App**

Unsigned binaries may be blocked by the operating system. To run the client:

- On **Windows**, choose _More Info → Run Anyway_ when prompted by SmartScreen.
- On **macOS**, go to **System Settings → Privacy & Security** and allow the app to run.

### **Docker Issues**

If Docker encounters problems or stale caches, clean up with:

```bash
docker system prune -af
```
