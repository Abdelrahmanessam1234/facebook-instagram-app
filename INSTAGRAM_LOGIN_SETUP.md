# Instagram Business Login Setup Guide

## Overview

This guide explains how to set up and use the Instagram Business Login feature in your application. Instagram Business Login is a custom OAuth flow that allows your app to request permissions for Instagram Business/Creator accounts.

## 🎯 Features

- **Direct Instagram Business/Creator account login**
- **Minimal permissions** - Only 3 scopes required:
  - `instagram_business_basic`
  - `instagram_business_manage_messages`
  - `instagram_business_manage_comments`
- **Long-lived tokens** - 60-day validity
- **Token refresh** - Extend tokens for another 60 days
- **Profile information** - Username, follower count, media count, etc.

## 🚀 Quick Start

### 1. Prerequisites

Before using Instagram Business Login, you need:

- A **Meta App** with Instagram product added
- An **Instagram Business or Creator account**
- The Instagram account must be linked to a Facebook Page
- Your app must be in **Development**, **Live**, or have **Advanced Access**

### 2. Create Instagram App Credentials

1. Go to [Meta App Dashboard](https://developers.facebook.com/apps/)
2. Select your app or create a new one
3. Add the **Instagram** product to your app
4. Navigate to **Instagram** > **API setup with Instagram login**
5. Complete the setup wizard:
   - Set up Instagram app
   - Configure app settings
   - **Set up Instagram business login**

### 3. Get Your Credentials

In the **Business login settings** section, you'll find:

- **Instagram App ID** - Your unique Instagram app identifier
- **Instagram App Secret** - Your app's secret key (keep this secure!)

⚠️ **Important**: These are **different** from your Facebook App ID and App Secret!

### 4. Configure OAuth Redirect URIs

In the App Dashboard under **Business login settings** > **OAuth redirect URIs**, add:

```
http://localhost:8080/instagram-login.html
https://yourdomain.com/instagram-login.html
```

Replace `yourdomain.com` with your actual domain.

### 5. Update the Code

Edit `instagram-login.html` and replace the placeholder values:

```javascript
const INSTAGRAM_APP_ID = 'YOUR_INSTAGRAM_APP_ID';
const INSTAGRAM_APP_SECRET = 'YOUR_INSTAGRAM_APP_SECRET';
```

⚠️ **Security Note**: Never expose your App Secret in client-side code in production. The token exchange should be done on your server.

## 📋 How It Works

### Authorization Flow

```
1. User clicks "Login with Instagram Business"
   ↓
2. Redirected to Instagram authorization page
   ↓
3. User grants permissions
   ↓
4. Instagram redirects back with authorization code
   ↓
5. Code exchanged for short-lived access token (1 hour)
   ↓
6. Short-lived token can be exchanged for long-lived token (60 days)
   ↓
7. Token can be refreshed for another 60 days
```

### Token Types

| Token Type | Validity | Use Case |
|------------|----------|----------|
| Short-lived | ~1 hour | Initial authentication |
| Long-lived | 60 days | Production use |
| Refreshed | 60 days | Extended access |

## 🔑 API Endpoints Used

1. **Authorization**: `https://www.instagram.com/oauth/authorize`
   - Initiates the login flow
   - Parameters: `client_id`, `redirect_uri`, `response_type`, `scope`

2. **Token Exchange**: `https://api.instagram.com/oauth/access_token`
   - Exchanges authorization code for access token
   - Method: POST
   - Parameters: `client_id`, `client_secret`, `grant_type`, `redirect_uri`, `code`

3. **Long-lived Token**: `https://graph.instagram.com/access_token`
   - Exchanges short-lived token for long-lived token
   - Method: GET
   - Parameters: `grant_type=ig_exchange_token`, `client_secret`, `access_token`

4. **Refresh Token**: `https://graph.instagram.com/refresh_access_token`
   - Refreshes long-lived token for another 60 days
   - Method: GET
   - Parameters: `grant_type=ig_refresh_token`, `access_token`

5. **Profile Data**: `https://graph.instagram.com/{user-id}`
   - Fetches Instagram profile information
   - Method: GET
   - Fields: `username`, `name`, `profile_picture_url`, `followers_count`, `follows_count`, `media_count`

## 🔐 Permissions (Scopes)

The app requests the following permissions:

### instagram_business_basic
- Access to basic account information
- Read profile data (username, name, profile picture)
- View account statistics (followers, following, posts)

### instagram_business_manage_messages
- Read and send Instagram Direct messages
- Manage conversations with customers
- Automated messaging capabilities

### instagram_business_manage_comments
- Read comments on your posts
- Reply to comments
- Moderate comments (hide, delete)

## 🛠️ Configuration Options

### Webhook URL

Change the webhook endpoint in `instagram-login.html`:

```javascript
const WEBHOOK_URL = 'https://your-webhook-url.com/endpoint';
```

This webhook receives:
- Access tokens (short-lived and long-lived)
- User ID and username
- Profile information
- Token expiration data

### Redirect URI

The redirect URI is automatically set to the current page URL:

```javascript
const REDIRECT_URI = window.location.origin + window.location.pathname;
```

You can customize this if needed, but make sure it matches one of your configured OAuth redirect URIs in the App Dashboard.

## 📱 Using the Login Page

### User Flow

1. **Navigate to Instagram Login**
   - Click "📷 Instagram Business Login" on the main page
   - Or go directly to `instagram-login.html`

2. **Authorize Access**
   - Click "Login with Instagram Business"
   - Log in to Instagram (if not already logged in)
   - Review and accept the requested permissions

3. **Get Long-Lived Token** (Recommended)
   - After successful login, click "🔄 Get Long-Lived Token (60 days)"
   - This extends your token validity to 60 days

4. **Open Agent**
   - Click "🤖 Open Agent →" to use the token with your AI agent
   - The token is automatically stored and will be available on future visits

### Token Management

Tokens are stored in `localStorage`:
- `instagram_business_access_token` - Short-lived token
- `instagram_business_long_lived_token` - Long-lived token
- `instagram_business_user_id` - Instagram user ID
- `instagram_business_username` - Instagram username

## 🔄 Token Refresh

To refresh a long-lived token:

**Requirements**:
- Token must be at least 24 hours old
- Token must still be valid (not expired)
- User must have granted `instagram_business_basic` permission

**Implementation**:
```javascript
const url = `https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=${token}`;
const response = await fetch(url);
const data = await response.json();
// New token valid for another 60 days
```

⚠️ **Important**: Tokens that haven't been refreshed in 60 days will expire and cannot be refreshed.

## 🚨 Troubleshooting

### Common Issues

#### 1. "Matching code was not found or was already used"
- Authorization codes can only be used once
- Code expires after 1 hour
- Clear your browser cache and try again

#### 2. "Invalid OAuth Redirect URI"
- Redirect URI must **exactly match** one in your App Dashboard
- Check for trailing slashes
- Verify protocol (http vs https)

#### 3. "OAuthException: Invalid Client Secret"
- Double-check your Instagram App Secret
- Make sure you're using Instagram credentials (not Facebook)

#### 4. "User ID not returned"
- Check API response structure
- Verify permissions were granted
- Ensure your app has proper access level

#### 5. Profile data not loading
- Verify `instagram_business_basic` permission is granted
- Check that the account is a Business or Creator account
- Ensure the account is linked to a Facebook Page

### Debug Mode

To enable debug logging, open browser console (F12) and look for:
- Token exchange responses
- Profile fetch results
- Webhook submission status

## 🔒 Security Best Practices

### Production Deployment

1. **Server-side Token Exchange**
   - Move token exchange logic to your backend
   - Never expose `INSTAGRAM_APP_SECRET` in client code
   - Use environment variables for sensitive data

2. **HTTPS Only**
   - Always use HTTPS in production
   - Configure OAuth redirect URIs with HTTPS

3. **State Parameter**
   - The app uses a random state parameter for CSRF protection
   - Don't disable this security feature

4. **Token Storage**
   - Consider encrypting tokens in localStorage
   - Implement token rotation
   - Clear tokens on logout

5. **Rate Limiting**
   - Instagram API has rate limits
   - Implement proper error handling
   - Cache profile data when possible

## 📊 API Response Examples

### Successful Token Exchange

```json
{
  "data": [
    {
      "access_token": "IGQWRPabc123...",
      "user_id": "17841405793187218",
      "permissions": "instagram_business_basic,instagram_business_manage_messages,instagram_business_manage_comments"
    }
  ]
}
```

### Long-lived Token Response

```json
{
  "access_token": "IGQWRPxyz789...",
  "token_type": "bearer",
  "expires_in": 5183944
}
```

### Profile Data Response

```json
{
  "username": "my_business_account",
  "name": "My Business Name",
  "profile_picture_url": "https://...",
  "followers_count": 12500,
  "follows_count": 350,
  "media_count": 487,
  "id": "17841405793187218"
}
```

## 📚 Additional Resources

- [Instagram Platform Documentation](https://developers.facebook.com/docs/instagram)
- [Business Login for Instagram](https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login/business-login-for-instagram)
- [Instagram API Reference](https://developers.facebook.com/docs/instagram-api)
- [Meta App Dashboard](https://developers.facebook.com/apps/)

## 🆘 Support

If you encounter issues:

1. Check the [Instagram Platform Changelog](https://developers.facebook.com/docs/instagram-platform/changelog) for breaking changes
2. Verify your app's access level in the App Dashboard
3. Review the Meta Developer Community forums
4. Check that your Instagram account meets all requirements

## ⚠️ Important Notes

### Scope Deprecation

- **Old scopes** (deprecated January 27, 2025):
  - `business_basic`
  - `business_manage_messages`
  - `business_manage_comments`

- **New scopes** (use these):
  - `instagram_business_basic`
  - `instagram_business_manage_messages`
  - `instagram_business_manage_comments`

### Access Levels

| Access Level | Who Can Use | Limitations |
|--------------|-------------|-------------|
| Standard | Accounts you own/manage | Added to app in dashboard |
| Advanced | Any Instagram Business account | Requires app review |

### Account Requirements

The Instagram account must be:
- ✅ Business or Creator account
- ✅ Linked to a Facebook Page
- ✅ Not a personal account

---

**Last Updated**: Based on Instagram API v20.0  
**Scope Deprecation Date**: January 27, 2025
