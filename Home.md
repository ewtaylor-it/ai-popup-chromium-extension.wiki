
# Introduction

Welcome to the **AI Pop-Up Chromium Extension** Wiki! This extension helps monitor visits to certain AI-related websites (like ChatGPT or Claude) and displays a pop-up warning or disclaimer to users before they interact with these services. The goal is to ensure users are aware of specific organisational policies or guidelines regarding AI usage.

This Wiki will guide you through everything you need to know about installing, configuring, and maintaining this extension—from simple local setups to full-scale enterprise deployments.

# Key Features

- **Domain Monitoring**  
  Monitors user visits to specified AI websites.
- **Customisable Warnings**  
  Display an overlay and pop-up with tailored messages or organisational disclaimers.
- **Flexible Configuration**  
  Dynamically update target domains via a local or remote JSON file.
- **Enterprise Deployment Ready**  
  Supports distribution through Group Policy and update manifests for Chrome and Edge.

# Repository Contents

- **`content.js`** – Handles the in-page display of the pop-up overlay.  
- **`background.js`** – Manages domain checks, script injection, and user “opt-out” logic.  
- **`target-hosts.json`** – Stores a list of AI websites (domains) to monitor.  
- **`manifest.json`** – Declares the extension’s permissions and scripts.  
- **`.crx` & `.xml` files** – Used for enterprise deployment (once the extension is packed).  

Refer to each page in this Wiki for more in-depth information.
