# Deployment Guide

This guide provides step-by-step instructions for deploying the Hotel Management System to various platforms.

## Prerequisites

- A Git repository (GitHub, GitLab, or Bitbucket)
- An account on your chosen hosting platform

## Platform-Specific Instructions

### 🌐 Netlify

#### Method 1: Drag & Drop (Fastest)
1. Visit [netlify.com](https://www.netlify.com/)
2. Sign up or log in
3. Drag and drop the entire project folder onto the Netlify dashboard
4. Your site will be live in seconds!

#### Method 2: Git Integration
1. Push your code to GitHub/GitLab/Bitbucket
2. Go to Netlify dashboard → "Add new site" → "Import an existing project"
3. Connect your repository
4. Netlify will auto-detect settings (already configured in `netlify.toml`)
5. Click "Deploy site"

#### Method 3: Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy

# Deploy to production
netlify deploy --prod
```

**Your site URL**: `https://your-site-name.netlify.app`

---

### ⚡ Vercel

#### Method 1: Git Integration (Recommended)
1. Visit [vercel.com](https://vercel.com/)
2. Sign up with GitHub/GitLab/Bitbucket
3. Click "New Project"
4. Import your repository
5. Vercel will auto-detect settings (already configured in `vercel.json`)
6. Click "Deploy"

#### Method 2: Vercel CLI
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

**Your site URL**: `https://your-site-name.vercel.app`

---

### 📄 GitHub Pages

1. **Push code to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click "Settings" → "Pages"
   - Under "Source", select your branch (usually `main` or `master`)
   - Select folder: `/ (root)`
   - Click "Save"

3. **Access your site**
   - URL: `https://your-username.github.io/repository-name`
   - It may take a few minutes to go live

4. **Custom Domain (Optional)**
   - Create a `CNAME` file in the root directory
   - Add your domain name: `example.com`
   - Configure DNS settings with your domain provider

---

### 🔥 Firebase Hosting

1. **Install Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

2. **Login**
   ```bash
   firebase login
   ```

3. **Initialize Firebase**
   ```bash
   firebase init hosting
   ```
   - Select "Use an existing project" or create a new one
   - Public directory: `.` (current directory)
   - Single-page app: `Yes`
   - Overwrite index.html: `No`

4. **Deploy**
   ```bash
   firebase deploy
   ```

**Your site URL**: `https://your-project-id.web.app`

---

### ☁️ AWS S3 + CloudFront

1. **Create S3 Bucket**
   - Go to AWS S3 Console
   - Create a new bucket
   - Enable static website hosting
   - Set index document: `index.html`

2. **Upload Files**
   - Upload all project files to the bucket
   - Make files publicly readable

3. **Configure CloudFront (Optional)**
   - Create CloudFront distribution
   - Point to S3 bucket
   - Configure caching

---

### 🚀 Surge.sh

1. **Install Surge**
   ```bash
   npm install -g surge
   ```

2. **Deploy**
   ```bash
   cd Hotel-Management-System-main
   surge
   ```
   - Enter your email
   - Choose a domain or use the suggested one

**Your site URL**: `https://your-site-name.surge.sh`

---

## Post-Deployment Checklist

- [ ] Test all pages load correctly
- [ ] Verify images display properly
- [ ] Test responsive design on mobile
- [ ] Check all links work
- [ ] Test form submissions
- [ ] Verify animations work smoothly
- [ ] Check browser console for errors
- [ ] Test on different browsers

## Custom Domain Setup

### For Netlify
1. Go to Site settings → Domain management
2. Click "Add custom domain"
3. Enter your domain
4. Follow DNS configuration instructions

### For Vercel
1. Go to Project settings → Domains
2. Add your domain
3. Configure DNS as instructed

### For GitHub Pages
1. Add `CNAME` file with your domain
2. Configure DNS with your provider:
   - Type: `CNAME`
   - Name: `@` or `www`
   - Value: `your-username.github.io`

## Environment Variables

This project doesn't require environment variables as it's fully client-side. However, if you add features that need API keys:

### Netlify
- Site settings → Environment variables

### Vercel
- Project settings → Environment Variables

## Troubleshooting

### Images Not Loading
- Check image paths are relative (not absolute)
- Ensure images are in the correct directories
- Verify file names match exactly (case-sensitive)

### 404 Errors
- Check `_redirects` file exists (for Netlify)
- Verify `vercel.json` routing (for Vercel)
- Ensure all HTML files are in the root directory

### Styling Issues
- Clear browser cache
- Check CSS file paths
- Verify CDN links are accessible

### Build Errors
- This is a static site - no build needed
- If using a platform that requires build, add empty build script:
  ```json
  {
    "scripts": {
      "build": "echo 'No build required'"
    }
  }
  ```

## Performance Optimization

1. **Image Optimization**
   - Compress images before uploading
   - Use WebP format where possible
   - Lazy load images

2. **CDN Usage**
   - External libraries are already using CDNs
   - Consider using a CDN for your static assets

3. **Caching**
   - Configure cache headers in platform settings
   - Use service workers for offline support (optional)

## Support

For deployment issues:
- Check platform-specific documentation
- Review error logs in platform dashboard
- Ensure all files are committed and pushed

---

**Happy Deploying! 🎉**

