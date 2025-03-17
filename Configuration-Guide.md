# `target-hosts.json`

- Stores the list of domains to be monitored.  
- Example contents:
  ```json
  [
    "chatgpt.com",
    "claude.ai",
    "bard.google.com"
  ]
  ```
- By default, `background.js` tries to fetch this file from GitHub. If it fails, it uses the **local** version in your extension package.

## Using the Local `target-hosts.json` Only

If you don’t want the extension to fetch a remote file, open `background.js` and look for:
```js
const targetHostUrl =
  "https://raw.githubusercontent.com/ewtaylor-it/ai-popup-chromium-extension/main/target-hosts.json";
```
Set this to `null`:
```js
const targetHostUrl = null;
```
The extension will then always rely on the local `target-hosts.json`.

# Pop-Up Customization

- **`content.js`** handles the look and feel of the pop-up.  
  - Change text content, styling, and behavior directly in the file.  
  - For example, the pop-up message is set in these lines:
    ```js
    header.innerText = `
      You are about to access a publicly-available Generative AI (GenAI) tool.
    `;
    ```

    and

    ```js
    paragraph.innerText = `
      The Administrative Guideline on the safe and responsible use of GenAI requires that you only use publicly-available information with publicly-available tools. You should never input information that is sensitive in nature (including confidential, personal or health information) into this tool. 
    
      Your use of this tool may be monitored by your organisation.

    `;
    ```

    and

    ```js
    bold.innerText =
    "By clicking 'Continue' you confirm your understanding of the above.";
    ```

    You can modify it to suit your organization’s guidelines.
