# n8n to GitHub Setup Guide

This guide shows you how to connect **n8n** to automatically deploy your website to GitHub Pages.

## ✅ Prerequisites

- [ ] GitHub account and this repository
- [ ] n8n account (cloud or self-hosted)
- [ ] GitHub Personal Access Token

## 📝 Step 1: Create GitHub Personal Access Token

1. Go to: https://github.com/settings/tokens
2. Click **Generate new token** → **Generate new token (classic)**
3. Give it a name: `n8n-deployment`
4. Select these permissions:
   - ✅ `repo` (Full control of private repositories)
   - ✅ `workflow` (Update GitHub Action workflows)
5. Click **Generate token**
6. **Copy and save** the token (you won't see it again!)

## 🔧 Step 2: Set Up n8n Workflow

### Create a New Workflow in n8n

1. Click **+ New Workflow**
2. Name it: `Deploy to GitHub`
3. Add these nodes:

### Node 1: Trigger (HTTP Request or Schedule)
Choose one:

**Option A: Manual Trigger**
- Use **Webhook** node
- Copy the webhook URL to test

**Option B: Schedule Trigger**
- Use **Schedule** node (e.g., daily at 9 AM)

### Node 2: GitHub API Call
- Add **HTTP Request** node
- Configuration:
  ```
  Method: POST
  URL: https://api.github.com/repos/jenniegraham72-lab/New-Workfkow-Update/dispatches
  
  Headers:
  - Accept: application/vnd.github.v3+json
  - Authorization: token YOUR_GITHUB_TOKEN
  - Content-Type: application/json
  
  Body:
  {
    "event_type": "deploy-from-n8n",
    "client_payload": {
      "message": "Deployed from n8n"
    }
  }
  ```

3. Replace `YOUR_GITHUB_TOKEN` with your actual token

### Node 3: Notification (Optional)
- Add **Email** or **Slack** node to notify on success/failure

## 🧪 Step 3: Test the Workflow

1. Click **Test Workflow** in n8n
2. Check your GitHub repository:
   - Go to **Actions** tab
   - You should see the workflow running
3. Wait for it to complete (usually 1-2 minutes)
4. Your website should be deployed! ✅

## 📊 Example n8n Workflow (JSON)

```json
{
  "nodes": [
    {
      "parameters": {},
      "name": "Start",
      "type": "n8n-nodes-base.start",
      "typeVersion": 1,
      "position": [250, 300]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.github.com/repos/jenniegraham72-lab/New-Workfkow-Update/dispatches",
        "authentication": "genericCredentialType",
        "genericAuth": {
          "key": "Authorization",
          "value": "token YOUR_GITHUB_TOKEN"
        },
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Accept",
              "value": "application/vnd.github.v3+json"
            },
            {
              "name": "Content-Type",
              "value": "application/json"
            }
          ]
        },
        "contentType": "application/json",
        "body": {
          "event_type": "deploy-from-n8n",
          "client_payload": {
            "message": "Deployed from n8n"
          }
        }
      },
      "name": "Deploy to GitHub",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [450, 300]
    }
  ],
  "connections": {
    "Start": {
      "main": [
        [
          {
            "node": "Deploy to GitHub",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

## 🔐 Security Tips

- **Never share** your GitHub token
- Use **GitHub organization secrets** if available
- Rotate tokens regularly
- Consider using **fine-grained tokens** for better security

## 🚨 Troubleshooting

### Workflow doesn't trigger?
- Check your GitHub token is valid
- Verify the repository name is correct
- Check n8n logs for errors

### Token expired?
- Generate a new token at https://github.com/settings/tokens
- Update the token in your n8n workflow

### Website not updating?
- Check the **Actions** tab in GitHub for errors
- Verify files are in the correct directory
- Check GitHub Pages settings

## 📚 Learn More

- GitHub Actions: https://docs.github.com/en/actions
- n8n HTTP Node: https://docs.n8n.io/nodes/n8n-nodes-base.httpRequest/
- GitHub API: https://docs.github.com/en/rest

---

**You're all set! Your n8n to GitHub deployment is ready.** 🎉
