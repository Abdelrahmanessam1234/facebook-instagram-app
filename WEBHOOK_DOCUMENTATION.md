# Webhook Integration Documentation

## Webhook URL
```
https://n8n.srv902523.hstgr.cloud/webhook/tokens-received
```

## Overview
The application automatically sends page access tokens with connected Instagram account data to the webhook. Data is sent in two scenarios:
1. When user loads their pages (after clicking "Show My Facebook Pages")
2. When user refreshes the page (if they have a previously selected page)

---

## Webhook Payload

### **Page Access Tokens with Instagram Accounts**

Sent when:
- User clicks "Show My Facebook Pages" (sends all pages)
- User refreshes the page (sends selected page only)

#### **Multiple Pages** (After Loading Pages)

```json
{
  "timestamp": "2025-10-07T12:36:00.456Z",
  "pages": [
    {
      "pageId": "987654321",
      "pageName": "My Business Page",
      "pageToken": "EAAKaxxx...",
      "instagram": {
        "id": "17841400000000000",
        "username": "myinstagram",
        "name": "My Instagram Business",
        "profilePictureUrl": "https://scontent.cdninstagram.com/...",
        "followersCount": 5432,
        "followsCount": 234,
        "mediaCount": 156
      }
    },
    {
      "pageId": "111222333",
      "pageName": "Another Page",
      "pageToken": "EAAKaxxx...",
      "instagram": null
    }
  ]
}
```

#### **Single Page** (On Page Refresh)

```json
{
  "timestamp": "2025-10-07T12:37:00.000Z",
  "pages": [
    {
      "pageId": "987654321",
      "pageName": "My Business Page",
      "pageToken": "EAAKaxxx...",
      "instagram": {
        "id": "17841400000000000",
        "username": "myinstagram",
        "name": "My Instagram Business",
        "profilePictureUrl": "https://scontent.cdninstagram.com/...",
        "followersCount": 5432,
        "followsCount": 234,
        "mediaCount": 156
      }
    }
  ]
}
```

**Fields:**
- `timestamp`: ISO 8601 timestamp of when the webhook was sent
- `pages`: Array of page objects (single page on refresh, multiple pages when loading)
  - `pageId`: Facebook Page ID
  - `pageName`: Name of the page
  - `pageToken`: Page access token (never expires unless reset)
  - `instagram`: Instagram account object (or `null` if no Instagram connected)
    - `id`: Instagram Business/Creator Account ID
    - `username`: Instagram username (without @)
    - `name`: Display name on Instagram
    - `profilePictureUrl`: URL to Instagram profile picture
    - `followersCount`: Number of followers
    - `followsCount`: Number of accounts following
    - `mediaCount`: Total number of media posts

---

## Webhook Trigger Points

1. **On Load Pages** → Sends all page tokens with Instagram data (waits for all Instagram accounts to load)
2. **On Page Refresh** → Sends selected page token with Instagram data (if user previously selected a page)

---

## Error Handling

- All webhook calls are **non-blocking** and won't interrupt the user experience
- Errors are logged to browser console only
- Failed webhook calls won't display alerts to the user
- Instagram data fetching errors will send `null` for that page's Instagram field

---

## Token Security Notes

⚠️ **Important**: Page tokens sent to the webhook are sensitive credentials:

- **Page Tokens**: Can manage Facebook pages and post on behalf of pages
- **Instagram Access**: Page tokens provide access to connected Instagram accounts

**Recommendations:**
- Ensure your n8n webhook endpoint is secured (HTTPS ✓)
- Store tokens securely in your n8n workflow
- Don't log tokens in plain text
- Implement token encryption if storing in database
- Set up proper access controls on your n8n instance

---

## Testing

To test the webhook integration:

1. Open the Facebook app in browser
2. Login with Facebook account
3. Click "Extend Login" button to get long-lived token
4. Click "Show My Facebook Pages"
5. Wait for all pages and Instagram accounts to load
6. Check n8n workflow - you should receive ONE payload with all pages and their Instagram data
7. Select a page and open Agent interface
8. **Refresh the page (F5)**
9. Check n8n workflow - you should receive ONE payload with the selected page and its Instagram data

---

## Sample n8n Workflow Structure

```
Webhook Trigger (tokens-received)
    ↓
Check if pages array exists
    ↓
For Each Page in pages array:
    ├─ Store Page ID
    ├─ Store Page Name
    ├─ Store Page Token
    └─ If instagram is not null:
        ├─ Store Instagram ID
        ├─ Store Instagram Username
        ├─ Store Instagram Name
        └─ Store Instagram Stats
```

---

## Additional API Usage

With the received page tokens, you can:

### Page Token:
- Post to page: `POST /{page-id}/feed`
- Get page insights: `GET /{page-id}/insights`
- Manage page subscriptions: `POST /{page-id}/subscribed_apps`
- Send messages: `POST /{page-id}/messages`

### Instagram (via Page Token):
- Get Instagram profile: `GET /{instagram-id}?fields=username,name,profile_picture_url`
- Get media: `GET /{instagram-id}/media`
- Reply to comments: `POST /{comment-id}/replies`
- Send messages: `POST /me/messages` (Instagram Messaging API)
- Get comments: `GET /{media-id}/comments`

---

## Example Webhook Processing in n8n

```javascript
// Example n8n code node to process webhook data
const pages = $json.pages;

// Process each page
for (const page of pages) {
  console.log(`Page: ${page.pageName} (${page.pageId})`);
  console.log(`Token: ${page.pageToken}`);
  
  if (page.instagram) {
    console.log(`Instagram: @${page.instagram.username}`);
    console.log(`Followers: ${page.instagram.followersCount}`);
  } else {
    console.log('No Instagram account connected');
  }
}

return pages.map(page => ({
  json: {
    pageId: page.pageId,
    pageName: page.pageName,
    pageToken: page.pageToken,
    hasInstagram: page.instagram !== null,
    instagramUsername: page.instagram?.username || null
  }
}));
```

---

## Contact & Support

For issues with webhook integration, check:
1. n8n workflow logs
2. Browser console (F12 → Console tab)
3. Network tab to see webhook requests/responses
4. Verify webhook URL is accessible

---

**Last Updated**: October 7, 2025
