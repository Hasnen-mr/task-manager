# 🔧 CORS Fix - Deploy Instructions

## ⚠️ Issue
CORS error: Backend is returning `'http://localhost:5173'` instead of production frontend URL.

## ✅ Fixed Files
1. **backend/src/index.ts** - Updated CORS to use `config.FRONTEND_ORIGIN` from environment variable
2. **backend/src/index.ts** - Updated session `sameSite` to `'none'` for production (required for cross-site cookies)

---

## 🚀 Deployment Steps

### Step 1: Push Code to GitHub
```bash
cd /home/ganesh/Downloads/Advanced-MERN-B2B-Teams-Project-Management-Saas-main/backend
git add .
git commit -m "Fix CORS: Use FRONTEND_ORIGIN from env variable"
git push origin main
```

### Step 2: Set Environment Variables in Render

Go to your Render backend service dashboard and add/update these environment variables:

```properties
# Server
PORT=8000
NODE_ENV=production

# Database
MONGO_URI=mongodb+srv://rahul:rahul@cluster0.nv076.mongodb.net/TaskManagerDB?retryWrites=true&w=majority&appName=Cluster0

# Session
SESSION_SECRET=ganesh
SESSION_EXPIRES_IN=24h

# Google OAuth (Add your real credentials)
GOOGLE_CLIENT_ID=<your-actual-google-client-id>
GOOGLE_CLIENT_SECRET=<your-actual-google-client-secret>
GOOGLE_CALLBACK_URL=https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/google/callback

# Frontend CORS (CRITICAL - Must be exact!)
FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app
FRONTEND_GOOGLE_CALLBACK_URL=https://expenses-tracker-frontend-mu7x.vercel.app/google/callback
```

### Step 3: Verify Environment Variables
**CRITICAL:** Make sure `FRONTEND_ORIGIN` is set to:
```
https://expenses-tracker-frontend-mu7x.vercel.app
```
⚠️ **No trailing slash!**
⚠️ **Must include https://**

### Step 4: Redeploy on Render
After pushing to GitHub and setting environment variables:
1. Go to Render dashboard
2. Your service should auto-deploy (if connected to GitHub)
3. Or click "Manual Deploy" → "Deploy latest commit"

### Step 5: Verify Fix
Once deployed, check the logs on Render:
```bash
# You should see:
Server listening on port 8000 in production
Connected to Mongo database
CORS configured for: https://expenses-tracker-frontend-mu7x.vercel.app
```

---

## 🧪 Test After Deployment

1. **Clear Browser Cache:**
   - Press `Ctrl+Shift+Del` (or `Cmd+Shift+Del` on Mac)
   - Clear "Cached images and files"
   - Or use Incognito/Private mode

2. **Test Login:**
   - Visit: https://expenses-tracker-frontend-mu7x.vercel.app
   - Open Browser DevTools (F12) → Console tab
   - Try to login
   - Should NOT see CORS error anymore

3. **Check Network Tab:**
   - F12 → Network tab
   - Try login
   - Check the `/api/auth/login` request
   - Response headers should include:
     ```
     Access-Control-Allow-Origin: https://expenses-tracker-frontend-mu7x.vercel.app
     Access-Control-Allow-Credentials: true
     ```

---

## 🔍 What Was Changed

### Before (Hardcoded):
```typescript
app.use(
  cors({
    origin: "http://localhost:5173", // ❌ Hardcoded localhost
    methods: ["GET", "POST", "PUT", "DELETE"],
    credentials: true,
  })
);
```

### After (Using Environment Variable):
```typescript
app.use(
  cors({
    origin: config.FRONTEND_ORIGIN || "http://localhost:5173", // ✅ Uses env variable
    methods: ["GET", "POST", "PUT", "DELETE"],
    credentials: true,
  })
);
```

### Session Config Update:
```typescript
sameSite: config.NODE_ENV === "production" ? "none" : "lax"
// Required for cross-site cookies when frontend and backend are on different domains
```

---

## ❗ Common Issues & Solutions

### Issue: Still getting CORS error after deploy
**Solution:** 
- Verify `FRONTEND_ORIGIN` is set correctly in Render (no typos!)
- Make sure you redeployed after setting env variables
- Clear browser cache or use Incognito mode

### Issue: Login works but session not persisting
**Solution:** 
- Verify `secure: true` and `sameSite: 'none'` are set in production
- Check `credentials: true` in CORS config

### Issue: Environment variable not being read
**Solution:**
- Check spelling of `FRONTEND_ORIGIN` in Render dashboard
- Redeploy after adding env variables
- Check Render logs for any startup errors

---

## 📋 Quick Checklist

- [ ] Pushed code changes to GitHub
- [ ] Set all environment variables in Render
- [ ] Verified `FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app` (exact)
- [ ] Set `NODE_ENV=production` in Render
- [ ] Deployed backend on Render
- [ ] Cleared browser cache
- [ ] Tested login at https://expenses-tracker-frontend-mu7x.vercel.app
- [ ] No CORS errors in browser console
- [ ] Can successfully login and use the app

---

## 🎯 Expected Result

After these changes, your CORS header will be:
```
Access-Control-Allow-Origin: https://expenses-tracker-frontend-mu7x.vercel.app
```

Instead of:
```
Access-Control-Allow-Origin: http://localhost:5173  ❌
```

This will allow your Vercel frontend to communicate with your Render backend! 🎉
