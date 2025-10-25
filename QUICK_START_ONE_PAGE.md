# Instagram Business Login - One-Page Quick Start

**⏱️ Setup Time: 5-10 minutes**

---

## 📋 Prerequisites
- [ ] Meta Developer Account
- [ ] Instagram Business/Creator Account
- [ ] Instagram linked to Facebook Page

---

## 🔑 Step 1: Get Credentials (3 min)

1. Go to https://developers.facebook.com/apps/
2. Select your app
3. Click **Instagram** → **API setup with Instagram login**
4. Go to section **3. Set up Instagram business login**
5. Copy these values:

```
Instagram App ID: _______________________________

Instagram App Secret: ___________________________
```

---

## ⚙️ Step 2: Configure Dashboard (2 min)

In the same section, add **OAuth Redirect URIs**:

```
http://localhost:8080/instagram-login.html
```

For production, also add:
```
https://yourdomain.com/instagram-login.html
```

Click **Save Changes**

---

## 💻 Step 3: Update Code (1 min)

Open `instagram-login.html`

Find lines ~120-121 and replace:

```javascript
const INSTAGRAM_APP_ID = '990602627938098';
const INSTAGRAM_APP_SECRET = 'YOUR_INSTAGRAM_APP_SECRET';
```

With your values from Step 1.

---

## 🚀 Step 4: Test Locally (2 min)

**Start server:**
```bash
python -m http.server 8080
```

**Open browser:**
```
http://localhost:8080/instagram-login.html
```

**Test flow:**
1. Click "Login with Instagram Business"
2. Authorize on Instagram
3. See your profile displayed ✅

---

## ⚡ Step 5: Get Long-Lived Token (30 sec)

After successful login:

1. Click "🔄 Get Long-Lived Token (60 days)"
2. Wait for success message ✅
3. Click "🤖 Open Agent →"

---

## ✅ Verification Checklist

You should see:
- [ ] Profile picture (if available)
- [ ] Username (@your_username)
- [ ] Follower count
- [ ] "✅ Long-lived token received!"
- [ ] Both buttons enabled

---

## 🔧 Quick Troubleshooting

**"Invalid OAuth Redirect URI"**
→ Exact match required. Check for trailing slashes.

**"Matching code was not found"**
→ Code already used. Clear localStorage and retry.

**"Invalid Client Secret"**
→ Using Instagram App Secret (not Facebook)?

**Profile not loading**
→ Is account Business/Creator type?

---

## 🎯 What You Get

✅ **3 Permissions:**
- instagram_business_basic
- instagram_business_manage_messages
- instagram_business_manage_comments

✅ **Features:**
- 60-day access tokens
- Profile information
- Message management
- Comment management

---

## 📚 Need More Help?

**Full Guide:** INSTAGRAM_LOGIN_SETUP.md  
**Checklist:** INSTAGRAM_SETUP_CHECKLIST.md  
**Compare Options:** LOGIN_COMPARISON.md

---

## 🚨 Security Note

⚠️ **For Production:**
Move token exchange to your server. Don't expose `INSTAGRAM_APP_SECRET` in client code!

---

## 🎉 Done!

Your Instagram Business Login is ready to use!

**Next Steps:**
1. Use with agent.html
2. View messages in messages.html
3. Build amazing features! 🚀

---

**Quick Reference:**

| What | Where |
|------|-------|
| Login Page | instagram-login.html |
| Full Setup | INSTAGRAM_LOGIN_SETUP.md |
| Credentials | Meta App Dashboard → Instagram |
| Test | http://localhost:8080/instagram-login.html |

---

**Print this page and follow along!** ✂️
