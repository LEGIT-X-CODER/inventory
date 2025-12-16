# 🚀 Deployment Guide - Inventory Management System

## Netlify Deployment Instructions

### Prerequisites
- GitHub account
- Netlify account (free tier works!)
- Supabase project with database setup

---

## Step 1: Prepare Supabase Database

1. Go to your Supabase project: https://bmcvzrndmqqcopdazucn.supabase.co
2. Navigate to **SQL Editor**
3. Run the `schema.sql` file to create tables
4. Run the `policies.sql` file to set up security policies

---

## Step 2: Get Your Credentials

From Supabase Dashboard → Settings → API:

- **SUPABASE_URL**: Your project URL
- **SUPABASE_ANON_KEY**: Public anon key (for frontend)
- **SUPABASE_SERVICE_ROLE_KEY**: Service role key (for backend)

Generate a strong JWT secret:
- Use: https://generate-secret.vercel.app/32
- Or run: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

---

## Step 3: Deploy to Netlify

### Option A: Using Netlify Dashboard (Recommended)

1. **Push code to GitHub** (already done if you're reading this!)

2. **Go to Netlify**: https://app.netlify.com/

3. **Click "Add new site" → "Import an existing project"**

4. **Connect to GitHub** and select your repository

5. **Configure build settings**:
   - **Base directory**: `frontend`
   - **Build command**: `npm install && npm run build`
   - **Publish directory**: `frontend/dist`

6. **Add Environment Variables** (IMPORTANT!):
   Click "Show advanced" → "New variable"
   
   Add these variables:
   ```
   VITE_SUPABASE_URL=https://bmcvzrndmqqcopdazucn.supabase.co
   VITE_SUPABASE_ANON_KEY=your_anon_key_here
   VITE_API_URL=http://localhost:5000 (or your backend URL)
   ```

7. **Click "Deploy site"**

### Option B: Using Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

---

## Step 4: Deploy Backend (Separate Service)

The backend needs to run on a Node.js server. Options:

### Option 1: Render.com (Free Tier Available)
1. Go to https://render.com/
2. Create new "Web Service"
3. Connect your GitHub repo
4. Set build command: `npm install`
5. Set start command: `npm start`
6. Add environment variables from `.env.example`

### Option 2: Railway.app
1. Go to https://railway.app/
2. "New Project" → "Deploy from GitHub"
3. Select your repo
4. Add environment variables
5. Deploy!

### Option 3: Heroku
```bash
heroku create your-inventory-backend
heroku config:set SUPABASE_URL=your_url
heroku config:set SUPABASE_SERVICE_ROLE_KEY=your_key
heroku config:set JWT_SECRET=your_secret
git push heroku main
```

---

## Step 5: Update Frontend API URL

After deploying backend, update frontend environment variable:

In Netlify Dashboard:
- Go to Site settings → Environment variables
- Update `VITE_API_URL` to your backend URL
- Redeploy the site

---

## Environment Variables Reference

### Frontend (Netlify)
```
VITE_SUPABASE_URL=https://bmcvzrndmqqcopdazucn.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
VITE_API_URL=https://your-backend-url.com
```

### Backend (Render/Railway/Heroku)
```
PORT=5000
SUPABASE_URL=https://bmcvzrndmqqcopdazucn.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
JWT_SECRET=your_strong_random_secret
```

---

## Troubleshooting

### Build Fails
- Check Node.js version (should be 18+)
- Verify all dependencies are in `package.json`
- Check build logs for specific errors

### API Connection Issues
- Verify backend URL is correct
- Check CORS settings in backend
- Ensure environment variables are set correctly

### Database Errors
- Verify Supabase credentials
- Check if tables are created (run schema.sql)
- Verify RLS policies are set (run policies.sql)

---

## Production Checklist

- [ ] Database tables created
- [ ] Environment variables set (NO hardcoded secrets!)
- [ ] Backend deployed and running
- [ ] Frontend deployed and accessible
- [ ] API connection working
- [ ] Authentication working
- [ ] Test all CRUD operations
- [ ] Check security policies

---

## Support

For issues, check:
- Netlify build logs
- Browser console for frontend errors
- Backend server logs
- Supabase logs

---

**Happy Deploying! 🚀**

