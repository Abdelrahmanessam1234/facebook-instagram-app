# Instagram Business Login - Setup Checklist

Use this checklist to ensure your Instagram Business Login is properly configured.

---

## ✅ Pre-Setup Checklist

### Account Requirements
- [ ] You have a **Meta Developer Account**
- [ ] You have an **Instagram Business or Creator account**
- [ ] Your Instagram account is **linked to a Facebook Page**
- [ ] You are an **admin** of the Facebook Page
- [ ] Your Instagram account is **active** (not disabled/restricted)

### App Prerequisites  
- [ ] You have created a **Meta App** in the developer dashboard
- [ ] The **Instagram product** is added to your app
- [ ] Your app is in **Development**, **Live**, or **Advanced Access** mode

---

## 🔧 Configuration Checklist

### Step 1: Meta App Dashboard Setup

#### Instagram Product Configuration
- [ ] Navigate to **Meta App Dashboard** → Your App → **Instagram**
- [ ] Click **API setup with Instagram login**
- [ ] Complete section **1. Set up Instagram app** ✓
- [ ] Complete section **2. Configure app settings** ✓
- [ ] Open section **3. Set up Instagram business login**

#### Business Login Settings
- [ ] Copy your **Instagram App ID** (save this!)
- [ ] Copy your **Instagram App Secret** (keep this secure!)
- [ ] Add redirect URIs to **OAuth redirect URIs**:
  - [ ] `http://localhost:8080/instagram-login.html` (for testing)
  - [ ] `https://yourdomain.com/instagram-login.html` (for production)
- [ ] Click **Save Changes**

#### Verify Redirect URIs
- [ ] No typos in redirect URIs
- [ ] No extra trailing slashes
- [ ] Protocol matches (http/https)
- [ ] Port number matches (if using localhost)

---

### Step 2: Code Configuration

#### Update instagram-login.html
- [ ] Open `instagram-login.html` in your editor
- [ ] Find line ~120-121 (Configuration section)
- [ ] Replace `INSTAGRAM_APP_ID` with your actual Instagram App ID
- [ ] Replace `INSTAGRAM_APP_SECRET` with your actual Instagram App Secret

#### Example:
```javascript
// BEFORE:
const INSTAGRAM_APP_ID = '990602627938098';
const INSTAGRAM_APP_SECRET = 'YOUR_INSTAGRAM_APP_SECRET';

// AFTER:
const INSTAGRAM_APP_ID = '1234567890123456'; // ← Your Instagram App ID
const INSTAGRAM_APP_SECRET = 'abcd1234efgh5678'; // ← Your Instagram App Secret
```

#### Webhook Configuration (Optional)
- [ ] Update `WEBHOOK_URL` if you want to receive token data
- [ ] Ensure your webhook endpoint is accessible
- [ ] Test webhook endpoint separately

---

### Step 3: Testing Setup

#### Local Server
- [ ] Start a local web server on port 8080:
  ```bash
  # Choose one:
  python -m http.server 8080
  # or
  npx http-server -p 8080
  # or
  php -S localhost:8080
  ```
- [ ] Server is running ✓
- [ ] No errors in console ✓

#### Browser Test
- [ ] Open `http://localhost:8080/instagram-login.html`
- [ ] Page loads without errors ✓
- [ ] No console errors (press F12) ✓
- [ ] "Login with Instagram Business" button is visible ✓

---

### Step 4: Authorization Test

#### Click Login Button
- [ ] Click "📷 Login with Instagram Business"
- [ ] Redirected to Instagram successfully ✓
- [ ] Instagram login page appears ✓

#### Instagram Authorization
- [ ] Log in to Instagram (if needed)
- [ ] **Authorization dialog** appears showing:
  - [ ] Your app name
  - [ ] Three permissions requested:
    - [ ] instagram_business_basic
    - [ ] instagram_business_manage_messages
    - [ ] instagram_business_manage_comments
- [ ] Click **Authorize** button

#### Return to App
- [ ] Redirected back to your app ✓
- [ ] Authorization code in URL (briefly) ✓
- [ ] URL is cleaned (code removed) ✓

#### Token Exchange
- [ ] Status shows: "⏳ Exchanging authorization code..."
- [ ] Then shows: "✅ Short-lived access token received!"
- [ ] No error messages ✓

#### Profile Display
- [ ] Instagram profile card appears
- [ ] Profile picture displays (if available)
- [ ] Username shows correctly: `@your_username`
- [ ] Stats show: posts, followers, following
- [ ] User ID is displayed

#### Token Information
- [ ] User ID is shown
- [ ] Token type shows "Short-lived"
- [ ] Buttons are enabled:
  - [ ] "🔄 Get Long-Lived Token (60 days)"
  - [ ] "🤖 Open Agent →"

---

### Step 5: Long-Lived Token Test

- [ ] Click "🔄 Get Long-Lived Token (60 days)"
- [ ] Button text changes to "⏳ Exchanging..."
- [ ] Status updates to: "✅ Long-lived token received! Valid for X days."
- [ ] Button returns to normal state
- [ ] Token type updates in display

---

### Step 6: Integration Test

#### Agent Page Test
- [ ] Click "🤖 Open Agent →"
- [ ] Redirected to `agent.html` ✓
- [ ] Agent page shows token loaded ✓
- [ ] Can enter prompts ✓
- [ ] "Send to AI" button is enabled ✓

#### Messages Page Test
- [ ] Click "💬 View Messages" (on agent page)
- [ ] Redirected to `messages.html` ✓
- [ ] Platform selector shows "Instagram Direct" ✓
- [ ] Can view messages ✓
- [ ] Can send messages ✓

---

### Step 7: Persistence Test

#### Refresh Page
- [ ] Close the browser tab
- [ ] Reopen `http://localhost:8080/instagram-login.html`
- [ ] Token is still loaded (shows profile) ✓
- [ ] Don't need to log in again ✓
- [ ] All features still work ✓

#### Clear Storage
- [ ] Open browser DevTools (F12)
- [ ] Go to **Application** → **Local Storage**
- [ ] Clear `instagram_business_*` keys
- [ ] Refresh page
- [ ] Back to login screen ✓

---

## 🌐 Production Deployment Checklist

### Domain Setup
- [ ] SSL certificate installed (HTTPS)
- [ ] Domain resolves correctly
- [ ] Upload files to web server
- [ ] Test access at `https://yourdomain.com/instagram-login.html`

### App Dashboard Updates
- [ ] Add production redirect URI to Meta App Dashboard
- [ ] Update **OAuth redirect URIs** with production URL
- [ ] Verify all settings saved

### Security Hardening
- [ ] **IMPORTANT**: Move token exchange to server-side
- [ ] Don't expose `INSTAGRAM_APP_SECRET` in client code
- [ ] Use environment variables for secrets
- [ ] Implement HTTPS-only
- [ ] Add CSRF protection (state parameter is included)
- [ ] Set up Content Security Policy (CSP)

### Code Updates
- [ ] Update `REDIRECT_URI` if using custom domain
- [ ] Update `WEBHOOK_URL` to production endpoint
- [ ] Remove any debug/console logs
- [ ] Minify JavaScript (optional)
- [ ] Test in production environment

### Monitoring
- [ ] Set up error logging
- [ ] Monitor webhook deliveries
- [ ] Track token refresh rates
- [ ] Monitor API rate limits
- [ ] Set up alerts for failures

---

## 🧪 Troubleshooting Checklist

### Issue: "Invalid OAuth Redirect URI"
- [ ] Redirect URI in dashboard **exactly matches** code
- [ ] Check for trailing slashes
- [ ] Verify protocol (http vs https)
- [ ] Confirm port number (if using localhost)
- [ ] Clear browser cache and try again

### Issue: "Matching code was not found or was already used"
- [ ] Don't refresh page during authorization
- [ ] Code can only be used once
- [ ] Start fresh: clear localStorage and retry

### Issue: "Invalid Client Secret"
- [ ] Using **Instagram** App Secret (not Facebook)
- [ ] Copy-paste secret carefully (no extra spaces)
- [ ] Regenerate secret in dashboard if needed

### Issue: Profile not loading
- [ ] Check browser console for errors (F12)
- [ ] Verify `instagram_business_basic` permission granted
- [ ] Ensure account is Business/Creator type
- [ ] Check network tab for failed API calls

### Issue: Token exchange fails
- [ ] Verify `INSTAGRAM_APP_ID` is correct
- [ ] Verify `INSTAGRAM_APP_SECRET` is correct
- [ ] Check console for specific error message
- [ ] Ensure redirect URI is approved in dashboard

### Issue: Can't get long-lived token
- [ ] Ensure short-lived token is valid (not expired)
- [ ] Check that `INSTAGRAM_APP_SECRET` is correct
- [ ] Verify network connection
- [ ] Check browser console for errors

---

## 📊 Verification Checklist

### ✅ Everything Working?

You should be able to:
- [ ] Click login button
- [ ] Authorize on Instagram
- [ ] Return to app automatically
- [ ] See your profile displayed
- [ ] Get short-lived token
- [ ] Exchange for long-lived token
- [ ] Navigate to agent page
- [ ] View messages
- [ ] Send messages/prompts
- [ ] Tokens persist across page refreshes
- [ ] Webhook receives data (if configured)

### 🎉 Success!

If all boxes are checked, your Instagram Business Login is fully configured and ready to use!

---

## 📝 Final Checks

### Documentation
- [ ] Review [INSTAGRAM_LOGIN_SETUP.md](INSTAGRAM_LOGIN_SETUP.md)
- [ ] Read [INSTAGRAM_QUICK_SETUP.md](INSTAGRAM_QUICK_SETUP.md)
- [ ] Check [LOGIN_COMPARISON.md](LOGIN_COMPARISON.md)
- [ ] Understand [INSTAGRAM_VISUAL_GUIDE.md](INSTAGRAM_VISUAL_GUIDE.md)

### User Instructions
- [ ] Prepare onboarding guide for your users
- [ ] Document which login method to use (FB vs IG)
- [ ] Create FAQ for common questions
- [ ] Set up support channel

### Maintenance
- [ ] Schedule token refresh reminders
- [ ] Monitor API version updates
- [ ] Watch for scope deprecations (Jan 27, 2025!)
- [ ] Plan for app review if needed (Advanced Access)

---

## 🆘 Need Help?

### Resources
- **Setup Issues**: Review [INSTAGRAM_LOGIN_SETUP.md](INSTAGRAM_LOGIN_SETUP.md)
- **Quick Reference**: Check [INSTAGRAM_QUICK_SETUP.md](INSTAGRAM_QUICK_SETUP.md)
- **Comparison**: Read [LOGIN_COMPARISON.md](LOGIN_COMPARISON.md)
- **Meta Docs**: [Instagram Business Login](https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login/business-login-for-instagram)

### Debug Steps
1. Open browser console (F12)
2. Check for error messages
3. Review network tab for failed requests
4. Verify all configuration values
5. Test with a fresh browser session
6. Clear localStorage and try again

---

## ✨ Bonus: Advanced Configuration

### Custom Styling
- [ ] Update CSS color scheme
- [ ] Add your brand logo
- [ ] Customize button text
- [ ] Modify layout

### Enhanced Features
- [ ] Add token refresh automation
- [ ] Implement token encryption
- [ ] Add multi-account support
- [ ] Build admin dashboard

### Analytics
- [ ] Track login success rate
- [ ] Monitor token usage
- [ ] Log API calls
- [ ] Set up performance metrics

---

**Checklist Version:** 1.0  
**Last Updated:** October 24, 2025  
**Tested With:** Instagram API v20.0

---

## 📋 Quick Status Check

Copy this section to track your progress:

```
Setup Status:
[ ] Meta App Dashboard configured
[ ] Credentials updated in code
[ ] Local testing successful
[ ] Long-lived token working
[ ] Agent integration working
[ ] Messages working
[ ] Ready for production

Deployment Status:
[ ] Production domain set up
[ ] SSL certificate installed
[ ] Production redirect URI added
[ ] Server-side token exchange (security)
[ ] Monitoring configured
[ ] Documentation complete

Status: ____________
Ready to launch: YES / NO
```

---

**Print this checklist and mark items as you complete them!** ✅
