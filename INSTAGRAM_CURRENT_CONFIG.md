# Instagram Business Login - Updated Configuration

## ✅ Current Setup (Updated)

### Embed URL (Configured)
```
https://www.instagram.com/oauth/authorize?force_reauth=true&client_id=683573637546098&redirect_uri=https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html&response_type=code&scope=instagram_business_basic%2Cinstagram_business_manage_messages%2Cinstagram_business_manage_comments%2Cinstagram_business_content_publish%2Cinstagram_business_manage_insights
```

### Configuration Details

**Instagram App ID:** `683573637546098`  
**Instagram App Secret:** `5dd4b478cc648f791807d0d79f0bc10a`  
**Redirect URI:** `https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html`

### Permissions (5 Scopes)

1. ✅ **instagram_business_basic**
   - Access basic account information
   - Read profile data, follower counts

2. ✅ **instagram_business_manage_messages**
   - Read and send Instagram Direct messages
   - Manage conversations with customers

3. ✅ **instagram_business_manage_comments**
   - Read comments on posts
   - Reply to and moderate comments

4. ✅ **instagram_business_content_publish** ⭐ NEW
   - Create and publish content (posts, stories)
   - Schedule content
   - Manage media

5. ✅ **instagram_business_manage_insights** ⭐ NEW
   - Access account insights and analytics
   - View engagement metrics
   - Track performance data

### Changes Made

✅ Updated `INSTAGRAM_APP_ID` to `683573637546098`  
✅ Updated `INSTAGRAM_APP_SECRET` to `5dd4b478cc648f791807d0d79f0bc10a`  
✅ Updated `REDIRECT_URI` to ngrok URL: `https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html`  
✅ Added `force_reauth=true` parameter  
✅ Added 2 new scopes:
   - `instagram_business_content_publish`
   - `instagram_business_manage_insights`

### Testing

1. **Open the page:**
   ```
   https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html
   ```

2. **Click "📷 Login with Instagram Business"**

3. **Authorize all 5 permissions** on Instagram

4. **You'll be redirected back** with authorization code

5. **Token exchange** happens automatically

### Alternative: Direct Link

You can also use the embed URL directly in an anchor tag:

```html
<a href="https://www.instagram.com/oauth/authorize?force_reauth=true&client_id=683573637546098&redirect_uri=https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html&response_type=code&scope=instagram_business_basic%2Cinstagram_business_manage_messages%2Cinstagram_business_manage_comments%2Cinstagram_business_content_publish%2Cinstagram_business_manage_insights">
  Login with Instagram Business
</a>
```

This is already commented out in the HTML for your reference.

### Meta App Dashboard

Make sure this redirect URI is added in your Meta App Dashboard:
```
https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html
```

**Location:**  
App Dashboard → Instagram → API setup with Instagram login → Business login settings → OAuth redirect URIs

### ngrok Note

⚠️ **Important:** ngrok URLs change when you restart ngrok. If you restart ngrok:

1. Get the new ngrok URL
2. Update `REDIRECT_URI` in `instagram-login.html`
3. Update the redirect URI in Meta App Dashboard
4. Update any embed URLs you're using

### What You Can Do Now

With the 5 scopes, your app can:

✅ Access basic profile info  
✅ Send and receive messages  
✅ Manage comments  
✅ **Publish content** (posts, stories)  
✅ **View insights** (analytics, metrics)

This gives you full Instagram Business API access!

---

**Configuration Status:** ✅ Complete and Ready  
**Last Updated:** October 24, 2025  
**ngrok URL:** https://94ca3fe9e6ec.ngrok-free.app  
**Test URL:** https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html
