# High-Level Overview

1. **`background.js`**  
   - Loads `target-hosts.json` (remotely or locally).  
   - Listens to browser navigation events (`chrome.webNavigation.onCompleted`).  
   - Checks if the domain is in `targetHosts`.  
   - Injects `content.js` if a new AI domain is detected.
2. **`content.js`**  
   - Runs in the context of the visited page.  
   - Creates an overlay pop-up with warnings or disclaimers.  
   - Includes a “Continue” button and an optional “don’t show again” checkbox.
3. **Messaging**  
   - Uses `chrome.runtime.sendMessage` to inform the background script of user actions (e.g., “opt out” or “continue”).  
   - The background script keeps track of which tabs/hosts have been warned or have opted out.

### File-by-File Summary

- **`content.js`**  
  Handles DOM manipulation to display the pop-up overlay.
- **`background.js`**  
  Manages the logic of domain detection and communication between the extension and content scripts.
- **`manifest.json`**  
  Declares permissions (e.g., `webNavigation`) and resources for the extension.
- **`target-hosts.json`**  
  Domain list specifying which sites should trigger the pop-up.
