# 🔒 Session/Authentication Fix Guide

## ⚠️ Error
```json
{"message":"Unauthorized. Please log in.","errorCode":"ACCESS_UNAUTHORIZED"}
```

## 🔧 Fixes Applied

### 1. Middleware Order Fix
**Problem:** CORS middleware was placed AFTER session middleware, causing preflight requests to fail.

**Solution:** Moved CORS to the top, before session and passport initialization.

```typescript
// ✅ CORRECT ORDER
app.use(cors({ ... }));           // 1. CORS first
app.use(express.json());           // 2. Body parsers
app.use(session({ ... }));         // 3. Session
app.use(passport.initialize());    // 4. Passport
app.use(passport.session());       // 5. Passport session
```

### 2. CORS Configuration Enhanced
Added `OPTIONS` method and `allowedHeaders` for preflight requests:

```typescript
app.use(
  cors({
    origin: config.FRONTEND_ORIGIN || "http://localhost:5173",
    methods: ["GET", "POST", "PUT", "DELETE", "OPTIONS"], // Added OPTIONS
    allowedHeaders: ["Content-Type", "Authorization"],      // Added headers
    credentials: true,
  })
);
```

---

## 🚀 Deployment Steps

### Step 1: Code Already Pushed ✅
```bash
commit 38e0845: "Fix middleware order: CORS before session"
```

### Step 2: Set Environment Variables in Render

**CRITICAL - Must set these EXACTLY:**

```properties
# Server
PORT=8000
NODE_ENV=production

# Database
MONGO_URI=mongodb+srv://rahul:rahul@cluster0.nv076.mongodb.net/TaskManagerDB?retryWrites=true&w=majority&appName=Cluster0

# Session (REQUIRED for authentication)
SESSION_SECRET=your-strong-secret-here-change-this
SESSION_EXPIRES_IN=24h

# CORS (MUST match frontend URL exactly!)
FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app

# Google OAuth
GOOGLE_CLIENT_ID=your-actual-google-client-id
GOOGLE_CLIENT_SECRET=your-actual-google-client-secret
GOOGLE_CALLBACK_URL=https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/google/callback
FRONTEND_GOOGLE_CALLBACK_URL=https://expenses-tracker-frontend-mu7x.vercel.app/google/callback
```

### Step 3: Verify Render Deployment
1. Go to Render dashboard
2. Check if auto-deploy triggered
3. Wait for deployment to complete
4. Check logs for errors

---

## 🧪 Testing After Deployment

### Test 1: Check CORS Headers
```bash
curl -I -X OPTIONS https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/login \
  -H "Origin: https://expenses-tracker-frontend-mu7x.vercel.app" \
  -H "Access-Control-Request-Method: POST"
```

**Expected Response Headers:**
```
Access-Control-Allow-Origin: https://expenses-tracker-frontend-mu7x.vercel.app
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
```

### Test 2: Test Login Flow
1. Clear browser cache/cookies or use Incognito mode
2. Visit: https://expenses-tracker-frontend-mu7x.vercel.app
3. Open DevTools (F12) → Application → Cookies
4. Try to login
5. Check if `session` cookie is set with these attributes:
   - ✅ Domain: `.onrender.com` or `expenses-tracker-backend-2-9z66.onrender.com`
   - ✅ Secure: `true`
   - ✅ HttpOnly: `true`
   - ✅ SameSite: `None`

### Test 3: Check Network Tab
1. F12 → Network tab
2. Login
3. Check `/api/auth/login` request:
   - ✅ Status: 200 OK
   - ✅ Response has user data
4. Check subsequent requests:
   - ✅ Include `Cookie: session=...` header
   - ✅ Don't get 401 Unauthorized

---

## 🔍 Common Issues & Solutions

### Issue 1: Still Getting 401 Unauthorized
**Possible Causes:**
1. ❌ Environment variables not set in Render
2. ❌ Render hasn't redeployed after code push
3. ❌ Browser cache still using old cookies

**Solutions:**
```bash
# Verify env variables are set in Render
# Especially check:
FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app
SESSION_SECRET=<should-be-set>
NODE_ENV=production
```

### Issue 2: Session Cookie Not Being Set
**Possible Causes:**
1. ❌ `secure: true` but frontend not on HTTPS
2. ❌ `sameSite: 'none'` not set for production
3. ❌ CORS `credentials: true` missing

**Solution:** All fixed in the code! Just need to deploy.

### Issue 3: CORS Preflight Still Failing
**Possible Causes:**
1. ❌ `FRONTEND_ORIGIN` doesn't match exactly
2. ❌ OPTIONS method not allowed
3. ❌ CORS middleware not first

**Solution:** Fixed in code - CORS is now first and allows OPTIONS.

### Issue 4: Session Works in Postman But Not Browser
**Cause:** Cross-origin cookie restrictions

**Solution:** 
- ✅ `sameSite: 'none'` - Already set
- ✅ `secure: true` - Already set for production
- ✅ `credentials: true` in CORS - Already set

---

## 🔐 Session Configuration Explained

### Cookie-Session Settings
```typescript
session({
  name: "session",                    // Cookie name
  keys: [config.SESSION_SECRET],      // Secret for signing
  maxAge: 24 * 60 * 60 * 1000,       // 24 hours
  secure: true,                       // HTTPS only (production)
  httpOnly: true,                     // Prevent JS access
  sameSite: "none"                    // Allow cross-site (required!)
})
```

**Why `sameSite: 'none'` is needed:**
- Frontend: `vercel.app` domain
- Backend: `onrender.com` domain
- These are different sites, so cookies are "cross-site"
- Without `sameSite: 'none'`, browser blocks the cookie

---

## 📋 Deployment Checklist

### Before Deploying:
- [x] Code pushed to GitHub (commit 38e0845)
- [ ] Environment variables set in Render
- [ ] `FRONTEND_ORIGIN` matches exactly (no typos!)
- [ ] `NODE_ENV=production` set
- [ ] `SESSION_SECRET` is set (not empty!)

### After Deploying:
- [ ] Render deployment completed successfully
- [ ] Check Render logs for startup errors
- [ ] Test CORS with curl command
- [ ] Clear browser cache/cookies
- [ ] Test login flow
- [ ] Verify session cookie is set
- [ ] Verify subsequent API calls work

---

## 🎯 Expected Behavior After Fix

1. **Login Request:**
   - POST `/api/auth/login`
   - Returns 200 OK with user data
   - Sets `session` cookie

2. **Session Cookie:**
   ```
   session=<encrypted-data>
   Domain: expenses-tracker-backend-2-9z66.onrender.com
   Secure: true
   HttpOnly: true
   SameSite: None
   ```

3. **Subsequent Requests:**
   - All API calls include session cookie automatically
   - Backend can read `req.user` from session
   - No more 401 Unauthorized errors

---

## 🆘 If Still Not Working

### Option 1: Check Render Logs
```bash
# In Render dashboard, go to Logs tab
# Look for:
- "Server listening on port 8000"
- "Connected to Mongo database"
- Any session/CORS errors
```

### Option 2: Enable Debug Logging
Add to backend temporarily:

```typescript
// In index.ts, after session middleware
app.use((req, res, next) => {
  console.log('Session:', req.session);
  console.log('User:', req.user);
  console.log('Cookies:', req.headers.cookie);
  next();
});
```

### Option 3: Test Locally First
```bash
# Backend .env
FRONTEND_ORIGIN=http://localhost:5173
NODE_ENV=development

# Start backend
npm run dev

# Start frontend
npm run dev

# Test if login works locally
# If local works but production doesn't, it's an env var issue
```

---

## 🎉 Summary

**What Changed:**
1. ✅ CORS moved to top of middleware stack
2. ✅ Added OPTIONS method to CORS
3. ✅ Added allowedHeaders to CORS
4. ✅ Code pushed to GitHub

**What You Need to Do:**
1. Set all environment variables in Render (see Step 2)
2. Wait for Render to auto-deploy
3. Clear browser cache
4. Test login

**The Fix:**
The main issues were middleware order (CORS not handling preflight) and missing OPTIONS method. With these fixed and proper environment variables set in Render, authentication should work! 🚀
