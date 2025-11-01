# 🔍 Login 401 Unauthorized - Troubleshooting Guide

## ⚠️ Current Error
```
POST https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/login 401 (Unauthorized)
GET https://expenses-tracker-backend-2-9z66.onrender.com/api/user/current 401 (Unauthorized)
```

## 🆕 Debug Logging Added

I've added debug endpoints and logging to help identify the issue:

### New Debug Endpoint
```
GET https://expenses-tracker-backend-2-9z66.onrender.com/debug/session
```

### Login Logs
The backend will now log:
- Login attempts with email and origin
- Passport authentication results
- Session creation success/failure
- Any errors during the process

---

## 🔍 Step-by-Step Debugging

### Step 1: Check Backend is Running
Visit in browser:
```
https://expenses-tracker-backend-2-9z66.onrender.com/
```

**Expected Response:**
```json
{
  "message": "Backend API is running",
  "environment": "production",
  "corsOrigin": "https://expenses-tracker-frontend-mu7x.vercel.app"
}
```

**If this fails:** Backend is down or not deployed.

### Step 2: Check Debug Endpoint BEFORE Login
Open browser and visit:
```
https://expenses-tracker-backend-2-9z66.onrender.com/debug/session
```

**Expected Response (before login):**
```json
{
  "session": {},
  "user": null,
  "isAuthenticated": false,
  "cookies": null,
  "origin": null
}
```

### Step 3: Check Render Logs
1. Go to Render dashboard
2. Open your backend service
3. Click on **Logs** tab
4. Try to login from frontend
5. Look for these log messages:
   ```
   Login attempt: { email: 'test@example.com', origin: 'https://...' }
   Passport authenticate callback: { err: null, user: true, info: undefined }
   Login successful, session created for user: <user-id>
   ```

**If you see errors in logs, that tells us what's wrong!**

### Step 4: Check CORS Headers
Open DevTools → Network tab, then login. Check the login request:

**Request Headers should include:**
```
Origin: https://expenses-tracker-frontend-mu7x.vercel.app
```

**Response Headers should include:**
```
Access-Control-Allow-Origin: https://expenses-tracker-frontend-mu7x.vercel.app
Access-Control-Allow-Credentials: true
Set-Cookie: session=...; Secure; HttpOnly; SameSite=None
```

**If Set-Cookie is missing:** Session isn't being created.

### Step 5: Check Browser Cookies
After login attempt (even if it fails):
1. F12 → Application tab → Cookies
2. Look for cookies from `expenses-tracker-backend-2-9z66.onrender.com`
3. Should see `session` cookie with:
   - ✅ Secure: true
   - ✅ HttpOnly: true
   - ✅ SameSite: None

**If no cookie:** Browser is blocking it or backend isn't setting it.

---

## 🔧 Likely Issues & Solutions

### Issue 1: Environment Variables Not Set in Render ⚠️

**Check these in Render Environment tab:**

```properties
NODE_ENV=production
SESSION_SECRET=ganesh
FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app
MONGO_URI=mongodb+srv://...
```

**How to verify:**
Look at the debug endpoint or root endpoint response - it shows `corsOrigin`.

**Solution:**
1. Set all environment variables in Render
2. Click "Manual Deploy" → "Deploy latest commit"
3. Wait for deployment to finish

### Issue 2: Database User Not Found

**Symptoms:**
- Render logs show: "User not found" or "Invalid credentials"
- Login returns 401 with message about invalid email/password

**Solution:**
You need to register a user first! The database might be empty.

**Test with Postman or curl:**
```bash
# Register a test user
curl -X POST https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "Test123!"
  }'

# Then try to login
curl -X POST https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -H "Origin: https://expenses-tracker-frontend-mu7x.vercel.app" \
  --cookie-jar cookies.txt \
  --cookie cookies.txt \
  -d '{
    "email": "test@example.com",
    "password": "Test123!"
  }'
```

### Issue 3: Session Secret Not Set

**Symptoms:**
- Render logs show session errors
- Cookie is not being set

**Solution:**
Make sure `SESSION_SECRET` is set in Render environment variables:
```
SESSION_SECRET=ganesh
```

### Issue 4: Cookie Not Being Sent with Subsequent Requests

**Symptoms:**
- Login works (returns 200)
- Cookie is set
- But `/api/user/current` returns 401

**Cause:** Browser not sending cookie with cross-origin requests

**Solution Checklist:**
- ✅ `withCredentials: true` in axios (already set in `lib/axios-client.ts`)
- ✅ `credentials: true` in CORS (already set in backend)
- ✅ `sameSite: 'none'` in session config (already set)
- ✅ `secure: true` in session config (already set)
- ⚠️ Frontend must use HTTPS (Vercel does this automatically)

### Issue 5: Render Cold Start

**Symptoms:**
- First request takes very long or fails
- Subsequent requests work

**Cause:** Render free tier spins down after inactivity

**Solution:**
- Wait 30 seconds after first request
- Refresh and try again
- Or upgrade to paid plan for always-on

---

## 🧪 Manual Testing Steps

### Test 1: Register User via API
```bash
curl -X POST https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@test.com",
    "password": "Test123!"
  }'
```

**Expected:** 201 Created

### Test 2: Login via API
```bash
curl -v -X POST https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/login \
  -H "Content-Type: application/json" \
  -H "Origin: https://expenses-tracker-frontend-mu7x.vercel.app" \
  -c cookies.txt \
  -d '{
    "email": "test@test.com",
    "password": "Test123!"
  }'
```

**Expected:** 
- 200 OK
- Response includes user data
- `Set-Cookie` header in response

### Test 3: Get Current User with Cookie
```bash
curl -v -X GET https://expenses-tracker-backend-2-9z66.onrender.com/api/user/current \
  -H "Origin: https://expenses-tracker-frontend-mu7x.vercel.app" \
  -b cookies.txt
```

**Expected:**
- 200 OK
- Returns user data

**If this works but browser doesn't:**
Browser cookie issue (SameSite/Secure/CORS)

---

## 📋 Quick Checklist

After Render deploys the new code:

- [ ] Visit `https://expenses-tracker-backend-2-9z66.onrender.com/` - Should return JSON
- [ ] Visit `/debug/session` - Should return session info
- [ ] Check Render **Environment** tab - All variables set
- [ ] Check Render **Logs** - No errors on startup
- [ ] Test login with curl - Works?
- [ ] Test login from frontend - Check Render logs for errors
- [ ] Check browser DevTools → Network → login request → Response Headers
- [ ] Check browser DevTools → Application → Cookies → session cookie present?

---

## 🎯 Most Common Solution

**90% of the time, the issue is:**

1. **Environment variables not set in Render**
   - Go to Render → Environment
   - Add `FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app`
   - Add `SESSION_SECRET=ganesh`
   - Add `NODE_ENV=production`
   - Click Save & Deploy

2. **No user in database**
   - Register a user via API or frontend
   - Then try to login

3. **Render cold start**
   - Wait 30 seconds
   - Try again

---

## 🆘 If Still Not Working

### Option 1: Share Render Logs
After trying to login, copy the logs from Render and share them. Look for:
- "Login attempt"
- "Passport authenticate callback"
- Any error messages

### Option 2: Test Debug Endpoint
Visit: `https://expenses-tracker-backend-2-9z66.onrender.com/debug/session`

Share the response.

### Option 3: Check Frontend Console
Share the complete error message from browser console, especially:
- The login request details
- The response data
- Any CORS errors

---

## ✅ Expected Working Flow

1. **User clicks Login**
2. **Frontend** sends POST to `/api/auth/login` with email/password
3. **Backend** validates credentials
4. **Backend** creates session and sets cookie
5. **Response** includes `Set-Cookie` header
6. **Browser** stores cookie
7. **Subsequent requests** automatically include cookie
8. **Backend** reads session from cookie
9. **Backend** finds user and allows access

**Any break in this chain causes 401 errors!**

---

## 🔑 Key Points

1. **CORS Origin must match exactly** - no trailing slash, include https://
2. **Session Secret must be set** - without it, sessions don't work
3. **Cookie needs SameSite=None for cross-origin** - already set
4. **Browser must be HTTPS** - Vercel provides this
5. **withCredentials must be true** - already set in axios

The debug logs will help us identify exactly where it's failing! 🔍
