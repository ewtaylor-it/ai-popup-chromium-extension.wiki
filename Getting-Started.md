
# Prerequisites

1. **Chromium-based Browser**  
   - Google Chrome  
   - Microsoft Edge  
   (Other Chromium-based browsers may work but are not officially tested.)
2. **Git** (optional)
   - If you want to clone the repository for development or local setup.
3. **Public or Internal Web Server** (enterprise deployments)  
   - Used to host `.crx` and `.xml` files if you plan to roll the extension out via Group Policy.

# Cloning the Repository

1. Click **Fork** on the main GitHub page if you want your own copy under a personal or organisational account.  
2. Open your terminal and run:  
   ```bash
   git clone https://github.com/ewtaylor-it/ai-popup-chromium-extension.git
   ```
3. Navigate to the cloned repository:  
   ```bash
   cd ai-popup-chromium-extension
   ```

# Basic Structure

```plaintext
ai-popup-chromium-extension/
|-- .github/
|-- images/
|-- LICENSE
|-- README.md
|-- background.js
|-- content.js
|-- manifest.json
|-- target-hosts.json
```
