# KeyGuardius - Vercel Deployment

🔐 Secure Roblox Key Management System

## 🚀 Quick Deploy to Vercel

### Method 1: Web Upload (Easiest)
1. Go to [vercel.com](https://vercel.com)
2. Sign up/Login (use GitHub account recommended)
3. Click **"Add New Project"**
4. Click **"Browse"** and upload this entire folder
5. Click **"Deploy"**
6. Done! Your site will be live at `keyguardius.vercel.app`

### Method 2: Vercel CLI
```bash
npm install -g vercel
cd keyguardius-vercel
vercel
```

## 📁 Files Included

- `index.html` - Homepage/Landing page
- `auth-page.html` - Login/Signup
- `dashboard.html` - Main dashboard
- `u.html` - User profile page
- `checkpoint.html` - Verification flow
- `verify.html` - Callback handler
- `404.html` - Custom 404 page
- `vercel.json` - Vercel configuration (enables clean URLs)

## ✨ Features

### Clean URLs Work!
- ✅ `keyguardius.vercel.app/u/Tom` → Works!
- ✅ `keyguardius.vercel.app/u.html?u=Tom` → Also works!
- ✅ `keyguardius.vercel.app/checkpoint/Tom/12345` → Works!

### Built-in Features
- 🔒 HWID Locking
- 🔗 Callback URL Integration (Work.ink, Lootlabs, etc.)
- 🔍 Search Functionality
- 🎨 Multiple Themes
- 📊 Admin Panel
- 🔑 Key Management
- ✅ Multi-step Verification

## 🌐 After Deployment

Your site will be live at: `https://keyguardius.vercel.app`

### Custom Domain (Optional)
1. Go to Vercel Dashboard
2. Select your project
3. Go to Settings → Domains
4. Add your custom domain

## 📝 First Steps After Deploy

1. Visit your site: `keyguardius.vercel.app`
2. Click **"Sign Up"**
3. Create account (default admin: Tom / Tocson12)
4. Go to Dashboard
5. Create a checkpoint
6. Share the profile URL!

## 🔧 Troubleshooting

**Site not loading?**
- Clear browser cache (Ctrl+Shift+R)
- Wait 1-2 minutes for deployment

**URLs not working?**
- Make sure `vercel.json` is uploaded
- Check Vercel deployment logs

**Need help?**
- Check Vercel deployment logs in dashboard
- Ensure all files are in root directory (not in subfolders)

## 📱 URLs Format

### Profile URLs
- Display: `keyguardius.vercel.app/u/Tom`
- Actual: Works with clean routing!

### Share URLs
Users will see clean URLs like `/u/Tom` but they'll work perfectly with Vercel's routing!

---

🎉 Enjoy your deployment on Vercel!
