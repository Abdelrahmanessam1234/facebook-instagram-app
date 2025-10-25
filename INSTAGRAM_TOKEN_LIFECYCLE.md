# 🔑 Instagram Token Lifecycle - Complete Guide

## Token Types & Duration

### 1️⃣ **Short-Lived Access Token**
- ⏱️ **Duration**: ~1 hour
- 🔄 **Obtained**: During initial OAuth login
- ✅ **Use**: Immediate testing, then exchange for long-lived token
- ⚠️ **Warning**: Expires quickly, not suitable for production

### 2️⃣ **Long-Lived Access Token**
- ⏱️ **Duration**: 60 days
- 🔄 **Obtained**: Exchange short-lived token
- ✅ **Use**: Production applications
- 🔄 **Refreshable**: Can be refreshed before expiration

### 3️⃣ **"Permanent" Token (Auto-Refreshed)**
- ⏱️ **Duration**: Effectively unlimited
- 🔄 **How**: Auto-refresh long-lived token every 53 days (before 60-day expiry)
- ✅ **Use**: Long-term automation, bots, services
- ⚠️ **Requirements**: Token must be refreshed at least once every 60 days

---

## 🎯 Your Current Setup

### What's Now Automated:

✅ **Short-lived → Long-lived exchange** (Manual button)
✅ **Auto-refresh scheduling** (Automatic, happens 7 days before expiry)
✅ **Token storage** (localStorage with expiration tracking)
✅ **Webhook notifications** (All token events sent to n8n)

### Token Lifecycle Flow:

```
1. Login with Instagram
   ↓
2. Get Short-Lived Token (1 hour)
   ↓
3. Click "Get Long-Lived Token" button
   ↓
4. Receive Long-Lived Token (60 days)
   ↓
5. Auto-refresh scheduled (53 days from now)
   ↓
6. [53 days later] Token auto-refreshes (extends 60 more days)
   ↓
7. Repeat step 6 forever = "Permanent" token ♾️
```

---

## 🚀 How to Use

### Step 1: Get Long-Lived Token

After logging in, click the **"🔄 Get Long-Lived Token (60 days)"** button:

- This exchanges your 1-hour token for a 60-day token
- The token is stored in localStorage
- An auto-refresh is scheduled for 53 days later

### Step 2: Let It Auto-Refresh

**You don't need to do anything!** The page will:

1. Calculate when the token expires
2. Schedule an auto-refresh 7 days before expiration
3. Automatically call Instagram's refresh endpoint
4. Update the token in localStorage
5. Send the new token to your webhook
6. Schedule the next refresh

### Step 3: Keep a Background Tab Open (Optional)

For true "permanent" tokens, you have two options:

#### **Option A: Browser Tab Open**
- Keep the Instagram login page open in a background tab
- The auto-refresh timer will run continuously
- Token refreshes automatically every 53 days

#### **Option B: Backend Automation (Recommended)**
- Store the long-lived token in your database
- Create a cron job or scheduled task
- Call Instagram's refresh endpoint every 50-55 days
- See "Backend Automation" section below

---

## 🔄 Manual Refresh (Optional)

You can manually refresh a long-lived token anytime:

### Using the API:

```javascript
// Refresh a long-lived token (extends it by another 60 days)
const response = await fetch(
  `https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=${YOUR_LONG_LIVED_TOKEN}`
);
const data = await response.json();

console.log('New token:', data.access_token);
console.log('Expires in:', data.expires_in, 'seconds');
```

### Requirements:
- Token must be refreshed **before** it expires
- Can only be refreshed once every 24 hours
- Each refresh extends the token by another 60 days

---

## 🤖 Backend Automation (For True Permanent Tokens)

### Option 1: n8n Scheduled Workflow

Create a new n8n workflow that runs every 50 days:

```json
{
  "name": "Instagram Token Auto-Refresh",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "days",
              "daysInterval": 50
            }
          ]
        }
      },
      "name": "Every 50 Days",
      "type": "n8n-nodes-base.scheduleTrigger",
      "position": [250, 300]
    },
    {
      "parameters": {
        "method": "GET",
        "url": "=https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token={{ $env.INSTAGRAM_TOKEN }}"
      },
      "name": "Refresh Token",
      "type": "n8n-nodes-base.httpRequest",
      "position": [450, 300]
    },
    {
      "parameters": {
        "url": "https://n8n.srv902523.hstgr.cloud/webhook/instagram-tokens-received",
        "method": "POST",
        "jsonBody": "={{ $json }}"
      },
      "name": "Store New Token",
      "type": "n8n-nodes-base.httpRequest",
      "position": [650, 300]
    }
  ]
}
```

### Option 2: Node.js Cron Job

```javascript
const cron = require('node-cron');
const axios = require('axios');

// Run every 50 days (at midnight)
cron.schedule('0 0 */50 * *', async () => {
  console.log('🔄 Refreshing Instagram token...');
  
  try {
    const token = process.env.INSTAGRAM_TOKEN;
    
    const response = await axios.get(
      `https://graph.instagram.com/refresh_access_token`,
      {
        params: {
          grant_type: 'ig_refresh_token',
          access_token: token
        }
      }
    );
    
    const newToken = response.data.access_token;
    const expiresIn = response.data.expires_in;
    
    console.log('✅ Token refreshed successfully!');
    console.log(`Valid for ${Math.floor(expiresIn / 86400)} more days`);
    
    // Store the new token (update your .env or database)
    process.env.INSTAGRAM_TOKEN = newToken;
    
  } catch (error) {
    console.error('❌ Token refresh failed:', error.response?.data || error.message);
  }
});
```

### Option 3: Python Script (with crontab)

```python
import requests
import os
from datetime import datetime

def refresh_instagram_token():
    token = os.environ.get('INSTAGRAM_TOKEN')
    
    if not token:
        print('❌ No token found in environment')
        return
    
    print(f'🔄 Refreshing token at {datetime.now()}')
    
    url = 'https://graph.instagram.com/refresh_access_token'
    params = {
        'grant_type': 'ig_refresh_token',
        'access_token': token
    }
    
    try:
        response = requests.get(url, params=params)
        data = response.json()
        
        if 'access_token' in data:
            new_token = data['access_token']
            expires_in = data['expires_in']
            days = expires_in // 86400
            
            print(f'✅ Token refreshed! Valid for {days} more days')
            
            # Update token in environment or database
            os.environ['INSTAGRAM_TOKEN'] = new_token
            
        else:
            print(f'❌ Refresh failed: {data}')
            
    except Exception as e:
        print(f'❌ Error: {str(e)}')

if __name__ == '__main__':
    refresh_instagram_token()
```

**Add to crontab** (runs every 50 days):
```bash
0 0 */50 * * /usr/bin/python3 /path/to/refresh_token.py
```

---

## 📊 Token Status Monitoring

### Check Token Expiration:

```javascript
// Get token metadata (doesn't work for Instagram, use stored timestamp instead)
const expiresAt = localStorage.getItem('instagram_business_token_expires_at');
const daysLeft = Math.floor((expiresAt - Date.now()) / (1000 * 60 * 60 * 24));

console.log(`Token expires in ${daysLeft} days`);

if (daysLeft < 7) {
  console.log('⚠️ Token expiring soon! Refresh now.');
}
```

### Monitor in Your Code:

```javascript
function checkTokenHealth() {
  const token = localStorage.getItem('instagram_business_long_lived_token');
  const expiresAt = localStorage.getItem('instagram_business_token_expires_at');
  
  if (!token) return { status: 'missing', message: 'No token found' };
  if (!expiresAt) return { status: 'unknown', message: 'Expiration unknown' };
  
  const now = Date.now();
  const daysLeft = Math.floor((expiresAt - now) / (1000 * 60 * 60 * 24));
  
  if (daysLeft < 0) return { status: 'expired', message: 'Token expired', daysLeft };
  if (daysLeft < 7) return { status: 'expiring_soon', message: 'Refresh recommended', daysLeft };
  if (daysLeft < 30) return { status: 'warning', message: 'Expires soon', daysLeft };
  
  return { status: 'healthy', message: 'Token is valid', daysLeft };
}

// Use it:
const health = checkTokenHealth();
console.log(`Token Health: ${health.status} - ${health.message} (${health.daysLeft} days left)`);
```

---

## ⚠️ Important Notes

### Token Refresh Rules:

1. ✅ **Can refresh**: Anytime before expiration (up to 60 days old)
2. ❌ **Cannot refresh**: After 24 hours since last refresh
3. ❌ **Cannot refresh**: After token has expired
4. ⚠️ **Best practice**: Refresh 5-10 days before expiration

### Token Security:

🔒 **Never expose tokens publicly:**
- Don't commit tokens to Git
- Don't log tokens in production
- Store tokens in environment variables or secure databases
- Use HTTPS for all token transmissions

### Token Invalidation:

Tokens become invalid if:
- User changes Instagram password
- User revokes app access in Instagram settings
- App is deleted or suspended
- User deletes their Instagram account

**Solution**: Implement error handling and re-authenticate when tokens fail

---

## 🎯 Quick Reference

| Action | Endpoint | Duration | Auto-Refresh |
|--------|----------|----------|--------------|
| Initial Login | OAuth flow | 1 hour | ❌ No |
| Get Long-Lived | `/access_token` (exchange) | 60 days | ❌ No |
| Refresh Token | `/refresh_access_token` | +60 days | ✅ Yes (page open) |
| Backend Cron | `/refresh_access_token` | +60 days | ✅ Yes (always) |

---

## ✅ Current Status

Your `instagram-login.html` page now includes:

✅ **Automatic refresh scheduling** (7 days before expiry)
✅ **Background auto-refresh** (while page is open)
✅ **localStorage persistence** (with expiration tracking)
✅ **Webhook notifications** (all token events logged)
✅ **Manual refresh button** (force refresh anytime)

### Next Steps for True Permanence:

1. **Extract the long-lived token** from localStorage
2. **Set up backend automation** (n8n, cron, or serverless function)
3. **Schedule refresh every 50 days** (safely before 60-day expiry)
4. **Monitor token health** (set up alerts for failures)

---

## 🆘 Troubleshooting

### "Token refresh failed"
- Check if token is already expired (must refresh before 60 days)
- Verify you're not refreshing too frequently (24-hour cooldown)
- Ensure token is a long-lived token (not short-lived)

### "Auto-refresh not working"
- Keep the page open in a background tab
- Check browser console for scheduled refresh time
- Or implement backend automation (recommended)

### "Token expired"
- You must log in again to get a fresh token
- Cannot refresh an expired token
- Set up auto-refresh earlier (e.g., 53 days instead of 59 days)

---

**Your tokens can now be effectively permanent! 🎉**

Just click the "Get Long-Lived Token" button, and the system will handle the rest. For production, move to backend automation for bulletproof reliability.
