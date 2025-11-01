# Deployment Configuration

## 🚀 Deployed URLs

- **Frontend (Vercel):** https://expenses-tracker-frontend-mu7x.vercel.app
- **Backend (Render):** https://expenses-tracker-backend-2-9z66.onrender.com

---

## ✅ Configuration Complete

### Backend Environment Variables (`.env`)
```properties
PORT=8000
NODE_ENV=production  # Change to production when deploying
MONGO_URI=mongodb+srv://rahul:rahul@cluster0.nv076.mongodb.net/TaskManagerDB
SESSION_SECRET=ganesh

# Google OAuth
GOOGLE_CLIENT_ID=<your-google-client-id>
GOOGLE_CLIENT_SECRET=<your-google-client-secret>
GOOGLE_CALLBACK_URL=https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/google/callback

# CORS & Frontend
FRONTEND_ORIGIN=https://expenses-tracker-frontend-mu7x.vercel.app
FRONTEND_GOOGLE_CALLBACK_URL=https://expenses-tracker-frontend-mu7x.vercel.app/google/callback
SESSION_EXPIRES_IN=24h
```

### Frontend Environment Variables (`.env`)
```properties
VITE_API_BASE_URL=https://expenses-tracker-backend-2-9z66.onrender.com/api
```

---

## 📋 Deployment Checklist

### Backend (Render)
1. ✅ Set environment variables in Render dashboard
2. ✅ Update `GOOGLE_CALLBACK_URL` to use production URL
3. ✅ Update `FRONTEND_ORIGIN` to allow CORS from Vercel
4. ✅ Update `FRONTEND_GOOGLE_CALLBACK_URL` for OAuth redirect
5. ⚠️ **TODO:** Change `NODE_ENV=production` in Render dashboard
6. ⚠️ **TODO:** Add your actual Google OAuth credentials

### Frontend (Vercel)
1. ✅ Set `VITE_API_BASE_URL` environment variable in Vercel dashboard
2. ✅ Backend API URL configured correctly
3. ✅ Build completed successfully

### Google OAuth Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Add authorized redirect URIs:
   - `https://expenses-tracker-backend-2-9z66.onrender.com/api/auth/google/callback`
3. Add authorized JavaScript origins:
   - `https://expenses-tracker-frontend-mu7x.vercel.app`
   - `https://expenses-tracker-backend-2-9z66.onrender.com`

---

## 🔐 Important Notes

1. **Never commit `.env` files to Git** - They contain sensitive credentials
2. **Set environment variables in hosting platforms:**
   - Render: Settings → Environment → Add Environment Variable
   - Vercel: Project Settings → Environment Variables
3. **Google OAuth:** Update the credentials in both `.env` and hosting platform
4. **Database:** MongoDB Atlas is configured and accessible from anywhere
5. **Session Secret:** Using "ganesh" - consider using a stronger secret in production

---

## 🧪 Testing Deployment

### Test Backend Health
```bash
curl https://expenses-tracker-backend-2-9z66.onrender.com/api/health
```

### Test Frontend
1. Visit: https://expenses-tracker-frontend-mu7x.vercel.app
2. Check browser console for API connection errors
3. Test login/logout functionality
4. Test Google OAuth login

### Common Issues
- **CORS Error:** Check `FRONTEND_ORIGIN` matches exactly (with https://)
- **API 404:** Verify `VITE_API_BASE_URL` ends with `/api`
- **OAuth Error:** Verify Google Cloud Console redirect URIs match exactly
- **Session Error:** Check `SESSION_SECRET` is set on backend

---

## 📦 Redeploy Commands

### Push to GitHub (triggers auto-deploy)
```bash
# Backend
cd backend
git add .
git commit -m "Update deployment config"
git push origin main

# Frontend
cd ../client
git add .
git commit -m "Update deployment config"
git push origin main
```

---

## 🎉 You're All Set!

Your application is now configured for production deployment with:
- ✅ Chat & Site Updates features
- ✅ Dynamic data (no mock/static data)
- ✅ Backend API on Render
- ✅ Frontend on Vercel
- ✅ MongoDB Atlas database
- ✅ Google OAuth ready (needs credentials)

**Next Steps:**
1. Add your Google OAuth credentials to Render environment variables
2. Change `NODE_ENV` to `production` in Render
3. Test the deployed application
4. Monitor Render logs for any errors
