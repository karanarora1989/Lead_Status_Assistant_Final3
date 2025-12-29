# Sales Central for RMs

AI-Powered Lead Management Assistant for Relationship Managers in the Lending Industry.

## ✅ Verified & Tested - Ready to Deploy!

This package has been tested and is ready for Vercel deployment.

---

## 🚀 Quick Deploy to Vercel

### Step 1: Create GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click **"New repository"** (+ icon, top right)
3. Repository name: `sales-central-for-rms`
4. Make it **Private** (recommended)
5. ✅ Check "Add a README file"
6. Click **"Create repository"**

### Step 2: Upload Files to GitHub

1. **Extract the zip file** you downloaded
2. In your new GitHub repo, click **"uploading an existing file"**
3. **Drag ALL files from the extracted folder:**
   ```
   ├── .env.example
   ├── .gitignore
   ├── index.html
   ├── package.json
   ├── postcss.config.js
   ├── README.md
   ├── tailwind.config.js
   ├── vercel.json
   ├── vite.config.js
   └── src/
       ├── App.jsx
       ├── index.css
       └── main.jsx
   ```
4. Commit message: "Initial commit - Sales Central app"
5. Click **"Commit changes"**

### Step 3: Deploy to Vercel

1. **Go to [vercel.com](https://vercel.com)**
2. **Sign up/Login** (use "Continue with GitHub")
3. Click **"Add New..." → "Project"**
4. **Import your repository:**
   - Find: `sales-central-for-rms`
   - Click **"Import"**
5. **Vercel will auto-detect Vite** ✅
   - Framework Preset: Vite (should be auto-filled)
   - Build Command: `npm run build` (auto-filled)
   - Output Directory: `dist` (auto-filled)
6. **⚠️ CRITICAL: Add Environment Variable**
   - Scroll down to "Environment Variables"
   - Name: `VITE_ANTHROPIC_API_KEY`
   - Value: Your Anthropic API key (starts with `sk-ant-...`)
   - Select: Production, Preview, Development (all 3)
7. Click **"Deploy"**
8. Wait 3-4 minutes
9. **Done!** 🎉

### Step 4: Get Your URL & Test

- You'll get a URL like: `https://sales-central-xyz.vercel.app`
- Click **"Visit"** to test
- Try: "Show my pipeline"
- Try: Type `#L001` to search leads
- ✅ Should work perfectly!

### Step 5: Share with Testers

Share the URL with your 20 testers:

```
Hi team! 👋

Sales Central is live for testing:
🔗 https://sales-central-xyz.vercel.app

Please test and share feedback!
```

---

## 📱 Features

- ✅ Lead Pipeline Management (26 sample leads across all stages)
- ✅ Smart Lead Search (type # in chat)
- ✅ AI Assistant powered by Claude Sonnet 4
- ✅ Reminder System for follow-ups
- ✅ Action Buttons (call, draft messages, etc.)
- ✅ Mobile Responsive
- ✅ Works on all devices

---

## 🔄 Making Updates

After initial deployment, any changes you push to GitHub will auto-deploy:

1. Edit files on GitHub (or use GitHub Desktop)
2. Commit changes
3. Vercel auto-deploys in 2 minutes ✅

---

## 💡 Tips

### Monitor Usage
- Anthropic Console: https://console.anthropic.com/settings/usage
- Check your API usage daily during testing

### Rate Limits
- With your $20/month subscription, you have rate limits (not cost limits)
- 20 users testing should be fine
- If you hit limits, users see "please wait" message

### Getting Help
- Vercel Docs: https://vercel.com/docs
- Anthropic Docs: https://docs.anthropic.com

---

## ✅ Checklist

Before deploying:
- [ ] Created GitHub repo (private recommended)
- [ ] Uploaded all files
- [ ] Got Anthropic API key from console.anthropic.com
- [ ] Signed up for Vercel with GitHub
- [ ] Imported repo to Vercel
- [ ] Added `VITE_ANTHROPIC_API_KEY` environment variable
- [ ] Deployed successfully
- [ ] Tested the URL
- [ ] Shared with testers

---

## 🎉 You're All Set!

Your app should deploy successfully and be ready for testing.

**Expected build time:** 3-4 minutes
**Expected build output:** ~2-3 MB dist folder
**Framework detected:** Vite ✅

If you see any issues, check:
1. Environment variable is set correctly
2. Vercel detected framework as "Vite"
3. Build logs show `npm run build` executed

Good luck with testing! 🚀
