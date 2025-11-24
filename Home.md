# MYDY LMS Client – Wiki

Welcome to the official wiki for the MYDY LMS Client (Unofficial) project.  
This wiki provides structured documentation for all components of the client, including the API, frontend, and MCP server.

The purpose of this project is to offer a faster, simpler, and more transparent alternative to the official MYDY LMS, with direct file access, accurate filenames, improved navigation, and an open API suitable for integrations.

---

## Documentation

Use the links below to explore each part of the system:

- [API Documentation](https://github.com/viraj-sh/mydylms-client/wiki/API-Documentation)  
  Details for all API endpoints, authentication flow, data models, and usage notes.

- [Frontend Documentation](https://github.com/viraj-sh/mydylms-client/wiki/Frontend-Documentation)  
  Structure of the static frontend, how it communicates with the API, and steps for customization.

- [MCP Documentation](https://github.com/viraj-sh/mydylms-client/wiki/MCP-Documentation)  
  Information about the MCP server, the `/mcp` endpoint, supported tools, and usage with LLM/MCP clients.

---

## Project Overview

The repository includes three main components:

- **API:** FastAPI-based backend for authentication, semesters, subjects, documents, attendance, and related features.  
- **Frontend:** Lightweight static interface designed to interact with the API.  
- **MCP Server:** Provides the Model Context Protocol endpoint for programmatic integrations.

Each component is open-source and can be used individually or together as part of the full client.

---

## Running the Client

The client can be run using:

- Prebuilt release  
- Docker image  
- Local development environment

For detailed setup instructions, refer to the main repository [README](https://github.com/viraj-sh/mydylms-client?tab=readme-ov-file#mydy-lms-client-unofficial).

---

## Disclaimer

This is an unofficial project intended for personal and educational use.  
It is not affiliated with DY Patil, MYDY, or any official LMS service.
