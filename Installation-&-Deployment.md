# Local Installation (Unpacked)

1. **Enable Developer Mode** in your browser:  
   - **Chrome**: Navigate to `chrome://extensions` and toggle on **Developer Mode**.  
   - **Edge**: Navigate to `edge://extensions` and toggle on **Developer Mode**.
2. **Load the Extension**:  
   - Click **Load Unpacked**.  
   - Select the local folder of your cloned repository.  
3. **Verification**:  
   - Navigate to a known AI domain in the `target-hosts.json` (e.g., `chatgpt.com`).  
   - A pop-up overlay should appear with your custom warning.

# Enterprise / Organisation Setup

1. **Pack the Extension**  
   - Go to `chrome://extensions` or `edge://extensions` > **Pack extension**.  
   - Select the folder with your `manifest.json`.  
   - A `.crx` file will be generated (e.g., `ai-popup-chromium-extension.crx`).
2. **Create the XML Update Manifest**  
   ```xml
   <?xml version='1.0' encoding='UTF-8'?>
   <gupdate xmlns="http://www.google.com/update2/response" protocol="2.0">
       <app appid="{extension_id}">
           <updatecheck codebase="https://{your_web_server}/ai-popup-chromium-extension.crx" version="1.0.0" />
       </app>
   </gupdate>
   ```
   - Replace `{extension_id}` with your real extension ID.  
   - Host `.crx` and `.xml` on a publicly or internally accessible server.
3. **Configure Group Policies** (Chrome/Edge)  
   - **ExtensionInstallAllowlist**: Add `{extension_id}`.  
   - **ExtensionInstallForcelist**:  
     ```
     {extension_id};https://{your_web_server}/ai-popup-chromium-extension.xml
     ```
   - **ExtensionInstallSources**:  
     ```
     https://{your_web_server}/*
     ```
4. **Apply Group Policy** and run:  
   ```bash
   gpupdate /force
   ```
   The extension should automatically install on target devices.
