# Hidden Webhook Button - Quick Reference

## 🎯 Purpose
A hidden button to manually send all page access tokens with Instagram account details to your n8n webhook.

---

## 📍 Location
The button appears in the "2. Your Pages with Tokens" section header, but is **hidden by default**.

---

## 🔓 How to Show the Button

### Option 1: Automatic (Recommended)
1. Login with Facebook
2. Click "Extend Login (Get Long-Lived Token)"
3. Click "Show My Facebook Pages"
4. Wait for all pages and Instagram accounts to load
5. **The button will automatically appear** when all data is loaded ✅

### Option 2: Keyboard Shortcut
Press **`Ctrl + Shift + W`** at any time to:
- Show the button (if hidden)
- Trigger the button (if already visible)

---

## 📤 What Gets Sent to Webhook

When you click the "📤 Send to Webhook" button, it sends:

```json
{
  "timestamp": "2025-10-07T12:36:00.456Z",
  "pages": [
    {
      "pageId": "987654321",
      "pageName": "My Business Page",
      "pageToken": "EAAKaxxx...",
      "category": "Local Business",
      "tasks": ["ANALYZE", "ADVERTISE", "MESSAGING", "MANAGE"],
      "link": "https://www.facebook.com/mybusinesspage",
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
      "category": "Brand",
      "tasks": ["ANALYZE", "MESSAGING"],
      "link": "https://www.facebook.com/anotherpage",
      "instagram": null
    }
  ]
}
```

**Note:** Pages without Instagram accounts will have `instagram: null`

---

## ✅ Success Feedback

After clicking the button:
- Button shows "📤 Sending..." while processing
- Success: Alert "✅ Page data sent to webhook successfully!"
- Error: Alert with error message
- Button returns to "📤 Send to Webhook" state

---

## 🔍 Debugging

Check the browser console (F12 → Console) for:
- `✅ Token data sent to webhook successfully` - Success
- `⚠️ Webhook response not OK:` - HTTP error
- `❌ Error sending token to webhook:` - Network/fetch error

---

## 🎮 Usage Scenarios

### Scenario 1: Manual Sync
You want to manually sync all your page tokens to n8n:
1. Load your pages
2. Press `Ctrl + Shift + W` or wait for button to appear
3. Click "📤 Send to Webhook"

### Scenario 2: Re-send After Error
n8n workflow failed to receive data:
1. Press `Ctrl + Shift + W` to show button
2. Click to resend all data

### Scenario 3: Testing
Testing your n8n webhook integration:
1. Press `Ctrl + Shift + W`
2. Send test data multiple times

---

## 🔐 Security Note

The button is hidden by default to prevent accidental token exposure. Only reveal it when:
- You're testing the webhook integration
- You need to manually sync tokens
- You're debugging webhook issues

---

## 🎨 Button Appearance

- **Hidden**: Not visible in UI
- **Visible**: Green button with 📤 icon
- **Disabled**: Grayed out (during sending)
- **Location**: Top-right of "2. Your Pages with Tokens" section

---

**Keyboard Shortcut**: `Ctrl + Shift + W`  
**Webhook URL**: `https://n8n.srv902523.hstgr.cloud/webhook/tokens-received`
