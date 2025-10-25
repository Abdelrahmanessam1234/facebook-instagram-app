# Facebook & Instagram Messaging Demo

## 🆕 NEW: Instagram Business Login

This app now supports **two separate login flows**:

1. **Facebook Login** (Original) - Access Facebook Pages and their connected Instagram accounts
2. **Instagram Business Login** (New) - Direct login to Instagram Business/Creator accounts

### Instagram Business Login Features:
- ✅ Direct Instagram Business/Creator account access
- ✅ Minimal permissions (3 scopes only)
- ✅ Long-lived tokens (60 days)
- ✅ Independent from Facebook Page requirements
- ✅ Simplified authorization flow

📖 **[Instagram Business Login Setup Guide](INSTAGRAM_LOGIN_SETUP.md)**  
⚡ **[Quick Setup Reference](INSTAGRAM_QUICK_SETUP.md)**

---

# Facebook & Instagram Messaging Demo

A clean, professional demo application for Meta App Review that demonstrates Facebook Page and Instagram messaging integration with an AI agent.

## 📋 Overview

This application provides a complete OAuth flow with token management:

1. **Login with Facebook** (popup via FB JS SDK)
2. **Token Exchange**: Short-lived → Long-lived (60 days)
3. **Page Token Retrieval**: Get permanent page access tokens
4. **AI Agent Integration**: Send messages to a configurable webhook with page tokens

## 🚀 Features

- **Facebook JS SDK** integration for secure popup OAuth
- **Three-tier token flow** (short-lived → long-lived → page tokens)
- **Page Management**: Subscribe webhooks, check Instagram connections
- **AI Agent Interface**: Clean prompt UI with webhook integration
- **localStorage** for client-side token persistence
- **Professional UI** suitable for Meta App Review

## 📁 File Structure

```
facebook-app-final/
├── index.html          # Main OAuth & token management page
├── agent.html          # AI agent prompt interface
├── oauth-popup.html    # Legacy popup helper (optional)
└── README.md           # This file
```

## 🔧 Setup Instructions

### 1. Facebook App Configuration

1. Go to [Meta for Developers](https://developers.facebook.com/apps/)
2. Create or select your app
3. Navigate to **Facebook Login → Settings**
4. Enable:
   - ✅ Client OAuth Login
   - ✅ Web OAuth Login
5. Add **Valid OAuth Redirect URIs**:
   ```
   http://localhost:5500/index.html
   http://localhost:5500/oauth-popup.html
   https://YOUR_NGROK_DOMAIN.ngrok-free.app/index.html
   https://YOUR_NGROK_DOMAIN.ngrok-free.app/oauth-popup.html
   ```
6. Save Changes

### 2. Configure App Credentials

Edit `index.html` line ~98:

```javascript
const APP_ID = 'YOUR_FACEBOOK_APP_ID'; // Replace with your App ID
```

### 3. (Optional) Token Exchange Setup

For the **Refresh Token** feature (short-lived → long-lived), you need the App Secret. 

⚠️ **SECURITY WARNING**: Never expose your App Secret in client-side code in production!

**For Demo/Testing Only:**
Edit `index.html` line ~136:
```javascript
const APP_SECRET = 'YOUR_APP_SECRET'; // TESTING ONLY - use backend in production
```

**For Production:**
Move token exchange to a backend server and call it from the frontend.

### 4. Configure Webhook Endpoint

Edit `agent.html` line ~66:

```javascript
const WEBHOOK_URL_DEFAULT = 'https://your-webhook.com/endpoint';
```

## 🎯 Usage Flow

### Step 1: Login & Token Exchange

1. Open `index.html` in your browser
2. Click **"Login with Facebook"**
3. Authorize the requested permissions:
   - `instagram_basic`
   - `instagram_manage_messages`
   - `pages_read_engagement`
   - `pages_show_list`
   - `business_management`
   - `pages_manage_metadata`
   - `pages_messaging`
4. After login, you'll see your **short-lived user token**
5. Click **"Refresh Token (60d)"** to exchange for a long-lived token
6. Click **"Get Page Tokens"** to retrieve permanent page access tokens

### Step 2: Page Management

For each page, you can:
- **Copy Token**: Copy the permanent page access token
- **Use for AI Agent →**: Store token and redirect to agent interface
- **Subscribe Webhook**: Subscribe the page to Messenger/IG webhooks
- **Check IG**: Verify if an Instagram Business Account is connected

### Step 3: AI Agent

1. After selecting a page, you'll be redirected to `agent.html`
2. The stored page token will be displayed
3. Enter your AI prompt in the textarea
4. Click **"Send to AI"** to POST to your webhook with payload:
   ```json
   {
     "token": "PAGE_ACCESS_TOKEN",
     "message": "Your prompt text"
   }
   ```
5. View the webhook response in the styled response box

## 🔐 Security Best Practices

### ✅ Do:
- Store tokens only in `localStorage` (not cookies or global variables)
- Use HTTPS for all production URLs
- Implement token refresh on your backend
- Validate webhook signatures with App Secret (backend only)
- Request only the permissions you actually need

### ❌ Don't:
- Commit App Secret to version control
- Expose App Secret in client-side JavaScript
- Use short-lived tokens for long-running operations
- Skip origin validation for postMessage events
- Trust client-side token validation

## 🧪 Local Development

### Serve Locally

**Option 1: Python**
```powershell
python -m http.server 5500
```

**Option 2: Node.js**
```powershell
npx http-server -p 5500
```

**Option 3: VS Code Live Server Extension**
- Install "Live Server" extension
- Right-click `index.html` → "Open with Live Server"

### Expose with ngrok

```powershell
ngrok http 5500
```

Copy the `https://...ngrok-free.app` URL and add it to your Facebook App's Valid OAuth Redirect URIs.

## 📊 Token Lifecycle

| Token Type | Lifespan | How to Get | Storage |
|------------|----------|------------|---------|
| **Short-lived User** | ~2 hours | `FB.login()` response | localStorage |
| **Long-lived User** | 60 days | Exchange with App Secret | localStorage |
| **Page Token** | Permanent* | `/me/accounts` with long-lived token | localStorage |

*Page tokens don't expire but can be invalidated if permissions change or the page admin removes your app.

## 🐛 Troubleshooting

### "URL Blocked" Error
- Ensure the exact redirect URI is whitelisted in your app settings
- Use the full URL including protocol (http/https)
- Ngrok URLs must be re-added each time the domain changes

### "init not called with valid version"
- Check that `GRAPH_API_VERSION` is a currently supported version (e.g., `v20.0`)
- See [Graph API Changelog](https://developers.facebook.com/docs/graph-api/changelog/)

### "No pages returned"
- Ensure your Facebook account manages at least one Page
- Check that `pages_show_list` permission was granted
- Verify the access token has not expired

### Webhook Subscription Fails
- Ensure your app has "Messenger" or "Instagram" product added
- Verify webhook URL is configured in App Dashboard
- Check that the page has granted necessary permissions

## 📝 Required Permissions

| Permission | Purpose |
|------------|---------|
| `instagram_basic` | Read Instagram account info |
| `instagram_manage_messages` | Send/receive Instagram DMs |
| `pages_read_engagement` | Read page engagement data |
| `pages_show_list` | List pages managed by user |
| `business_management` | Manage business assets |
| `pages_manage_metadata` | Subscribe page to webhooks |
| `pages_messaging` | Send/receive Messenger messages |

## 🔗 Useful Links

- [Meta for Developers](https://developers.facebook.com/)
- [Graph API Explorer](https://developers.facebook.com/tools/explorer/)
- [Facebook Login Documentation](https://developers.facebook.com/docs/facebook-login/web)
- [Messenger Platform Docs](https://developers.facebook.com/docs/messenger-platform/)
- [Instagram Messaging API](https://developers.facebook.com/docs/messenger-platform/instagram)

## 📄 License

This is a demo application for Meta App Review purposes.

## 🆘 Support

For issues related to:
- **Facebook/Instagram APIs**: Check [Meta Developer Community](https://developers.facebook.com/community/)
- **App Review**: See [App Review Guidelines](https://developers.facebook.com/docs/app-review)
- **Permissions**: Review [Permissions Reference](https://developers.facebook.com/docs/permissions/reference)

---

**Last Updated**: October 2, 2025  
**Graph API Version**: v20.0  
**Tested Browsers**: Chrome, Edge, Firefox
