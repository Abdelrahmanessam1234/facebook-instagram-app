# Instagram Token Exchange - n8n Webhook Setup

## 🔒 Why Server-Side Token Exchange is Required

Instagram's API **blocks direct browser requests** due to CORS policy. The token exchange **MUST** happen on your server to:

1. **Protect your App Secret** - Never expose it in client-side code
2. **Comply with Instagram's security requirements**
3. **Avoid CORS errors**

## ⚡ Quick Fix: Create n8n Webhook

### Step 1: Create New n8n Workflow

1. Go to your n8n instance: `https://n8n.srv902523.hstgr.cloud`
2. Click **+ Create New Workflow**
3. Name it: "Instagram Token Exchange"

### Step 2: Add Webhook Node

1. Add **Webhook** node
2. Configure:
   - **Method**: POST
   - **Path**: `instagram-token-exchange`
   - **Response Mode**: Last Node
   
Your webhook URL will be:
```
https://n8n.srv902523.hstgr.cloud/webhook/instagram-token-exchange
```

### Step 3: Add HTTP Request Node

1. Add **HTTP Request** node after webhook
2. Configure:
   - **Method**: POST
   - **URL**: `https://api.instagram.com/oauth/access_token`
   - **Authentication**: None
   - **Send Body**: Yes
   - **Body Content Type**: Form-Data
   - **Specify Body**: Using Fields Below

3. **Body Parameters** (Form-Data):
   ```
   client_id: {{ $json.body.client_id }}
   client_secret: {{ $json.body.client_secret }}
   grant_type: {{ $json.body.grant_type }}
   redirect_uri: {{ $json.body.redirect_uri }}
   code: {{ $json.body.code }}
   ```

### Step 4: Add Response Node (Optional)

1. Add **Respond to Webhook** node
2. Configure:
   - **Response Mode**: Respond Using JSON
   - **Response Body**: `{{ $json }}`

### Step 5: Save & Activate

1. Click **Save**
2. Toggle workflow to **Active**
3. Test the webhook

## 📋 Complete n8n Workflow (JSON)

Copy and paste this into n8n (Import from JSON):

```json
{
  "name": "Instagram Token Exchange",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "instagram-token-exchange",
        "responseMode": "lastNode"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [250, 300]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.instagram.com/oauth/access_token",
        "sendBody": true,
        "contentType": "form-urlencoded",
        "bodyParameters": {
          "parameters": [
            {
              "name": "client_id",
              "value": "={{ $json.body.client_id }}"
            },
            {
              "name": "client_secret",
              "value": "={{ $json.body.client_secret }}"
            },
            {
              "name": "grant_type",
              "value": "={{ $json.body.grant_type }}"
            },
            {
              "name": "redirect_uri",
              "value": "={{ $json.body.redirect_uri }}"
            },
            {
              "name": "code",
              "value": "={{ $json.body.code }}"
            }
          ]
        },
        "options": {}
      },
      "name": "Exchange Token",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 3,
      "position": [450, 300]
    },
    {
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ $json }}"
      },
      "name": "Respond to Webhook",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [650, 300]
    }
  ],
  "connections": {
    "Webhook": {
      "main": [
        [
          {
            "node": "Exchange Token",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Exchange Token": {
      "main": [
        [
          {
            "node": "Respond to Webhook",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": true
}
```

## 🧪 Test the Webhook

### Using curl:

```bash
curl -X POST https://n8n.srv902523.hstgr.cloud/webhook/instagram-token-exchange \
  -H "Content-Type: application/json" \
  -d '{
    "code": "TEST_CODE",
    "client_id": "683573637546098",
    "client_secret": "5dd4b478cc648f791807d0d79f0bc10a",
    "redirect_uri": "https://94ca3fe9e6ec.ngrok-free.app/instagram-login.html",
    "grant_type": "authorization_code"
  }'
```

### Expected Response:

```json
{
  "data": [
    {
      "access_token": "IGQWRP...",
      "user_id": "17841405...",
      "permissions": "instagram_business_basic,instagram_business_manage_comments,instagram_business_manage_messages"
    }
  ]
}
```

## 🔄 Alternative: Simple Server-Side Script

If you prefer not to use n8n, here are alternatives:

### Option A: PHP Script

Create `token-exchange.php` on your server:

```php
<?php
header('Access-Control-Allow-Origin: *');
header('Content-Type: application/json');

$input = json_decode(file_get_contents('php://input'), true);

$data = [
    'client_id' => $input['client_id'],
    'client_secret' => $input['client_secret'],
    'grant_type' => $input['grant_type'],
    'redirect_uri' => $input['redirect_uri'],
    'code' => $input['code']
];

$ch = curl_init('https://api.instagram.com/oauth/access_token');
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query($data));
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

$response = curl_exec($ch);
$httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
curl_close($ch);

http_response_code($httpCode);
echo $response;
?>
```

### Option B: Node.js/Express

```javascript
const express = require('express');
const cors = require('cors');
const axios = require('axios');

const app = express();
app.use(cors());
app.use(express.json());

app.post('/token-exchange', async (req, res) => {
  try {
    const { client_id, client_secret, grant_type, redirect_uri, code } = req.body;
    
    const formData = new URLSearchParams();
    formData.append('client_id', client_id);
    formData.append('client_secret', client_secret);
    formData.append('grant_type', grant_type);
    formData.append('redirect_uri', redirect_uri);
    formData.append('code', code);
    
    const response = await axios.post(
      'https://api.instagram.com/oauth/access_token',
      formData,
      { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
    );
    
    res.json(response.data);
  } catch (error) {
    res.status(error.response?.status || 500).json({
      error: error.response?.data || error.message
    });
  }
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

### Option C: Python/Flask

```python
from flask import Flask, request, jsonify
from flask_cors import CORS
import requests

app = Flask(__name__)
CORS(app)

@app.route('/token-exchange', methods=['POST'])
def token_exchange():
    data = request.json
    
    payload = {
        'client_id': data['client_id'],
        'client_secret': data['client_secret'],
        'grant_type': data['grant_type'],
        'redirect_uri': data['redirect_uri'],
        'code': data['code']
    }
    
    response = requests.post(
        'https://api.instagram.com/oauth/access_token',
        data=payload
    )
    
    return jsonify(response.json()), response.status_code

if __name__ == '__main__':
    app.run(port=3000)
```

## ✅ After Setup

Once your webhook/server is ready:

1. The `instagram-login.html` file has been updated to use your webhook
2. Test the full login flow
3. Authorization code will be sent to your webhook
4. Webhook exchanges it for a token server-side
5. Token is returned to the browser

## 🔒 Security Notes

✅ **DO**: Keep app secret on server only  
✅ **DO**: Use HTTPS for all requests  
✅ **DO**: Validate webhook inputs  
✅ **DO**: Log token exchanges for debugging  

❌ **DON'T**: Expose app secret in client code  
❌ **DON'T**: Store tokens in plain text  
❌ **DON'T**: Skip CSRF validation  

## 🆘 Troubleshooting

### Webhook returns 404
- Check the webhook URL is correct
- Ensure n8n workflow is activated
- Verify the path matches exactly

### Webhook returns 400
- Check all required fields are sent
- Verify redirect_uri matches exactly
- Ensure code hasn't expired (1 hour limit)

### Still getting CORS error
- Ensure you're using the webhook URL, not Instagram's API directly
- Check n8n/server CORS headers are set correctly
- Clear browser cache and try again

---

**Current Webhook URL:**
```
https://n8n.srv902523.hstgr.cloud/webhook/instagram-token-exchange
```

**Status:** ⚠️ Needs to be created in n8n

**Next Step:** Create the n8n workflow above, then test your Instagram login!
