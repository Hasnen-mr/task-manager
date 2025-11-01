# 🔧 RENDER ENVIRONMENT SETUP - COPY & PASTE THESE VALUES

## ⚠️ THE PROBLEM:
Your session cookie has `Secure: false` because `NODE_ENV` is not set to `production` in Render.
This causes browsers to reject the cookie over HTTPS, resulting in 401 Unauthorized errors.

---

## ✅ SOLUTION: Set These Environment Variables in Render

### Step-by-Step Instructions:

1. Go to: https://dashboard.render.com
2. Click on: `expenses-tracker-backend-2`
3. Click on: **Environment** (in left sidebar)
4. Click: **Add Environment Variable** button
5. Add each variable below (copy the exact values):

---

## 📋 ENVIRONMENT VARIABLES TO ADD:

### 1. NODE_ENV
```
NODE_ENV=production
```
**⚠️ CRITICAL! Without this, secure cookies won't work!**

### 2. SESSION_SECRET
```
SESSION_SECRET=ganesh
```

### 3. FRONTEND_ORIGIN
```
FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app
```
**⚠️ No trailing slash! Include https://**

### 4. MONGO_URI
```
MONGO_URI=mongodb+srv://rahul:rahul@cluster0.nv076.mongodb.net/TaskManagerDB?retryWrites=true&w=majority&appName=Cluster0
```

### 5. PORT
```
PORT=8000
```

### 6. BASE_PATH
```
BASE_PATH=/api
```

### 7. SESSION_EXPIRES_IN
```
SESSION_EXPIRES_IN=24h
```

### 8. GOOGLE_CALLBACK_URL
```
GOOGLE_CALLBACK_URL=https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/google/callback
```

### 9. FRONTEND_GOOGLE_CALLBACK_URL
```
FRONTEND_GOOGLE_CALLBACK_URL=https://expenses-tracker-frontend-mu7x.vercel.app/google/callback
```

### 10. GOOGLE_CLIENT_ID (Optional - for Google OAuth)
```
GOOGLE_CLIENT_ID=your-google-client-id-here
```

### 11. GOOGLE_CLIENT_SECRET (Optional - for Google OAuth)
```
GOOGLE_CLIENT_SECRET=your-google-client-secret-here
```

---

## 🚀 AFTER ADDING VARIABLES:

1. Click **"Save Changes"** button
2. Render will automatically redeploy (wait 2-3 minutes)
3. Check the logs to confirm:
   - "Server listening on port 8000 in **production**" ← Should say production!
   - "Connected to Mongo database"

---

## 🧪 TEST AFTER DEPLOYMENT:

### 1. Clear Browser Cache
- Press `Ctrl+Shift+Delete`
- Check "Cookies" and "Cached images"
- Click "Clear data"

### 2. Test Login
- Go to: https://expenses-tracker-frontend-mu7x.vercel.app
- Try to login
- Should work now!

### 3. Verify Cookie is Secure
- Open DevTools (F12) → Network tab
- Login
- Click on `/login` request → Cookies tab
- Cookie should now show: `Secure: true` ✅

---

## 📸 HOW TO VERIFY IT WORKED:

After Render redeploys, check these:

1. **Render Logs should show:**
   ```
   Server listening on port 8000 in production  ← Should say "production"
   ```

2. **Root endpoint should return:**
   ```json
   {
     "message": "Backend API is running",
     "environment": "production",  ← Should be "production"
     "corsOrigin": "http://localhost:5173/"
   }
   ```

3. **Login cookie should have:**
   ```
   Secure: true  ← Should be true now!
   ```

---

## ⚡ QUICK COPY-PASTE FORMAT:

If Render has a bulk input option, paste this:

```
NODE_ENV=production
SESSION_SECRET=ganesh
FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app
MONGO_URI=mongodb+srv://rahul:rahul@cluster0.nv076.mongodb.net/TaskManagerDB?retryWrites=true&w=majority&appName=Cluster0
PORT=8000
BASE_PATH=/api
SESSION_EXPIRES_IN=24h
GOOGLE_CALLBACK_URL=https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/google/callback
FRONTEND_GOOGLE_CALLBACK_URL=https://expenses-tracker-frontend-mu7x.vercel.app/google/callback
```

---

## 🎯 WHY THIS FIXES THE PROBLEM:

**Before (without NODE_ENV=production):**
```typescript
secure: config.NODE_ENV === "production"  // false
// Cookie: Secure=false ❌
// Browser over HTTPS: "Nope, rejecting this cookie!"
```

**After (with NODE_ENV=production):**
```typescript
secure: config.NODE_ENV === "production"  // true
// Cookie: Secure=true ✅
// Browser over HTTPS: "Perfect, accepting this cookie!"
```

---

## 🆘 IF STILL NOT WORKING:

After setting the variables and redeploying:

1. Share screenshot of Render **Logs** tab
2. Share screenshot of Render **Environment** tab (to confirm variables are set)
3. Share screenshot of browser **Network** tab → login request → Response Headers

---

## ✅ SUCCESS INDICATORS:

You'll know it's working when:
- ✅ Login returns 200 OK
- ✅ Session cookie shows `Secure: true`
- ✅ `/api/user/current` returns user data (not 401)
- ✅ Frontend loads dashboard successfully

---

## 🎉 ONCE IT WORKS:

The entire app should function normally:
- ✅ Login/Logout
- ✅ All API endpoints
- ✅ Chat feature
- ✅ Site Updates feature
- ✅ Tasks, Projects, Workspaces
- ✅ Everything!

The root cause of ALL the 401 errors is just this one missing environment variable: `NODE_ENV=production`

Set it, wait for redeploy, clear cache, and test! 🚀
