# Instagram Business Login - Quick Setup Reference

## 🔗 Embed URL Template

Use this URL format in your Meta App Dashboard under **Instagram** > **API setup with Instagram login** > **Set up Instagram business login**:

### For Local Development:
```
https://www.instagram.com/oauth/authorize?client_id=YOUR_INSTAGRAM_APP_ID&redirect_uri=http://localhost:8080/instagram-login.html&response_type=code&scope=instagram_business_basic,instagram_business_manage_messages,instagram_business_manage_comments
```

### For Production:
```
https://www.instagram.com/oauth/authorize?client_id=YOUR_INSTAGRAM_APP_ID&redirect_uri=https://yourdomain.com/instagram-login.html&response_type=code&scope=instagram_business_basic,instagram_business_manage_messages,instagram_business_manage_comments
```

## 📝 Replace These Values:

1. **`YOUR_INSTAGRAM_APP_ID`** - Your Instagram App ID from App Dashboard
2. **`http://localhost:8080/instagram-login.html`** or **`https://yourdomain.com/instagram-login.html`** - Your actual redirect URI

## ⚙️ App Dashboard Configuration

### Step-by-Step:

1. **Go to App Dashboard**
   - Navigate to https://developers.facebook.com/apps/
   - Select your app

2. **Instagram Product Settings**
   - Sidebar: Click **Instagram**
   - Click **API setup with Instagram login**

3. **Set Up Business Login**
   - Section: **3. Set up Instagram business login**
   - Click **Business login settings**

4. **Configure Settings**
   
   **Instagram App ID:**
   ```
   (Displayed in the dashboard - copy this)
   ```
   
   **Instagram App Secret:**
   ```
   (Displayed in the dashboard - keep this secure!)
   ```
   
   **OAuth Redirect URIs:**
   ```
   http://localhost:8080/instagram-login.html
   https://yourdomain.com/instagram-login.html
   ```
   
   **Deauthorize Callback URL:** (Optional)
   ```
   https://yourdomain.com/instagram-deauth
   ```
   
   **Data Deletion Callback URL:** (Optional)
   ```
   https://yourdomain.com/instagram-data-deletion
   ```

5. **Save Changes**

## 🎯 Required Scopes

The following scopes are configured in the embed URL and must be approved:

| Scope | Description |
|-------|-------------|
| `instagram_business_basic` | Access to basic account information |
| `instagram_business_manage_messages` | Read and send Instagram Direct messages |
| `instagram_business_manage_comments` | Read and reply to comments |

## 🔐 Code Configuration

After getting your credentials, update `instagram-login.html`:

```javascript
// Line 120-121 in instagram-login.html
const INSTAGRAM_APP_ID = '990602627938098'; // Replace with YOUR Instagram App ID
const INSTAGRAM_APP_SECRET = 'YOUR_INSTAGRAM_APP_SECRET'; // Replace with YOUR Instagram App Secret
```

## 🚀 Testing Your Setup

### 1. Start Local Server:
```bash
# Using Python
python -m http.server 8080

# Or using Node.js http-server
npx http-server -p 8080

# Or using PHP
php -S localhost:8080
```

### 2. Open in Browser:
```
http://localhost:8080/instagram-login.html
```

### 3. Click "Login with Instagram Business"

### 4. Expected Flow:
- ✅ Redirect to Instagram
- ✅ Show permission dialog
- ✅ Redirect back to your app
- ✅ Display profile info
- ✅ Show access token status

## ⚠️ Common Setup Mistakes

### ❌ Wrong: Using Facebook App credentials
```javascript
const INSTAGRAM_APP_ID = '792457677095890'; // This is Facebook App ID!
```

### ✅ Correct: Using Instagram App credentials
```javascript
const INSTAGRAM_APP_ID = '990602627938098'; // This is Instagram App ID
```

---

### ❌ Wrong: Redirect URI mismatch
**Dashboard:** `http://localhost:8080/instagram-login.html`  
**Code:** `http://localhost:8080/instagram-login.html/` ← Extra trailing slash!

### ✅ Correct: Exact match
**Dashboard:** `http://localhost:8080/instagram-login.html`  
**Code:** `http://localhost:8080/instagram-login.html`

---

### ❌ Wrong: Using old deprecated scopes
```
scope=business_basic,business_manage_messages,business_manage_comments
```

### ✅ Correct: Using new scopes
```
scope=instagram_business_basic,instagram_business_manage_messages,instagram_business_manage_comments
```

## 🧪 Test Checklist

- [ ] Instagram App ID is correct
- [ ] Instagram App Secret is correct (not Facebook credentials)
- [ ] Redirect URI exactly matches dashboard configuration
- [ ] Redirect URI is added to approved list in dashboard
- [ ] Using new scope names (instagram_business_*)
- [ ] Local server is running on correct port
- [ ] Instagram account is Business or Creator type
- [ ] Instagram account is linked to a Facebook Page

## 📱 Button/Link Example

If you want to create a direct link or button that starts the login flow:

### HTML Button:
```html
<a href="https://www.instagram.com/oauth/authorize?client_id=YOUR_INSTAGRAM_APP_ID&redirect_uri=https://yourdomain.com/instagram-login.html&response_type=code&scope=instagram_business_basic,instagram_business_manage_messages,instagram_business_manage_comments">
  Login with Instagram Business
</a>
```

### Or use the page's built-in button:
The `instagram-login.html` page already has this configured. Just navigate users to that page.

## 🔄 Token Lifecycle

```
Authorization → Short-lived Token (1 hour)
                      ↓
               Exchange for Long-lived Token (60 days)
                      ↓
               Refresh Token (extends for another 60 days)
                      ↓
               Must refresh before expiration
```

## 📊 Integration with Your App

### Webhook Configuration

The Instagram login page sends token data to:

```javascript
const WEBHOOK_URL = 'https://n8n.srv902523.hstgr.cloud/webhook/instagram-tokens-received';
```

**Payload sent:**
```json
{
  "timestamp": "2025-10-24T10:30:00.000Z",
  "type": "instagram_business",
  "access_token": "IGQWRPabc123...",
  "user_id": "17841405793187218",
  "username": "my_business",
  "token_type": "short_lived",
  "profile": {
    "username": "my_business",
    "name": "My Business",
    "followers_count": 12500,
    "follows_count": 350,
    "media_count": 487
  }
}
```

Change this URL in `instagram-login.html` if you need a different endpoint.

## 🆘 Need Help?

1. **Check Console Logs** (F12 in browser)
2. **Review API responses** in Network tab
3. **Verify credentials** in App Dashboard
4. **Test with curl** to isolate issues
5. **Check Instagram Platform Status** for outages

## 📚 Related Files

- `instagram-login.html` - Main login page
- `INSTAGRAM_LOGIN_SETUP.md` - Comprehensive guide
- `agent.html` - Agent interface (uses the tokens)
- `messages.html` - Message viewer (supports Instagram)

---

**Quick Start Time:** ~10 minutes  
**Technical Level:** Intermediate  
**Prerequisites:** Meta Developer Account, Instagram Business Account
