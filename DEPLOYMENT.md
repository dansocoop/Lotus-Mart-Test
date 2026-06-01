# Deployment Guide - Lotus Mart

## Option 1: Deploy to Vercel (Recommended)

### Method A: Using Vercel CLI

1. **Install Vercel CLI:**
```bash
npm install -g vercel
```

2. **Login to Vercel:**
```bash
vercel login
```

3. **Deploy from project directory:**
```bash
cd /path/to/lotus-mart
vercel
```

4. **Follow the prompts:**
   - Set up and deploy? **Y**
   - Which scope? Select your account
   - Link to existing project? **N**
   - Project name? **lotus-mart** (or your choice)
   - In which directory is your code? **./**
   - Want to override settings? **N**

5. **Production deployment:**
```bash
vercel --prod
```

### Method B: Using Vercel Dashboard

1. **Push code to GitHub:**
```bash
git init
git add .
git commit -m "Initial commit - Lotus Mart"
git remote add origin <your-github-repo-url>
git push -u origin main
```

2. **Import to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Configure project:
     - Framework Preset: **Vite**
     - Build Command: `pnpm run build`
     - Output Directory: `dist`
     - Install Command: `pnpm install`
   - Click **Deploy**

## Option 2: Deploy to Netlify

1. **Build the project:**
```bash
pnpm run build
```

2. **Install Netlify CLI:**
```bash
npm install -g netlify-cli
```

3. **Deploy:**
```bash
netlify deploy --prod --dir=dist
```

Or use Netlify's drag-and-drop interface at [netlify.com/drop](https://app.netlify.com/drop)

## Option 3: Deploy to GitHub Pages

1. **Install gh-pages:**
```bash
pnpm add -D gh-pages
```

2. **Update package.json:**
```json
{
  "scripts": {
    "predeploy": "pnpm run build",
    "deploy": "gh-pages -d dist"
  },
  "homepage": "https://yourusername.github.io/lotus-mart"
}
```

3. **Deploy:**
```bash
pnpm run deploy
```

## Option 4: Self-Hosting (VPS/Dedicated Server)

### Using Nginx

1. **Build the project:**
```bash
pnpm run build
```

2. **Copy dist folder to server:**
```bash
scp -r dist/* user@your-server:/var/www/lotus-mart/
```

3. **Nginx configuration:**
```nginx
server {
    listen 80;
    server_name lotusmart.com www.lotusmart.com;
    root /var/www/lotus-mart;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Enable gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

4. **Restart Nginx:**
```bash
sudo systemctl restart nginx
```

## Environment Variables

If you need to add environment variables:

1. **Create `.env` file:**
```env
VITE_API_URL=https://api.lotusmart.com
VITE_ADMIN_PASSWORD=your-secure-password
```

2. **Add to Vercel:**
   - Go to Project Settings → Environment Variables
   - Add each variable

3. **Use in code:**
```typescript
const apiUrl = import.meta.env.VITE_API_URL;
```

## Pre-Deployment Checklist

- [ ] Test all pages locally
- [ ] Verify cart functionality
- [ ] Test checkout flow
- [ ] Check admin panel login
- [ ] Test responsive design on mobile
- [ ] Optimize images (if needed)
- [ ] Update contact information
- [ ] Test on different browsers
- [ ] Run build to check for errors: `pnpm run build`

## Post-Deployment

1. **Test the live site:**
   - Navigate through all pages
   - Test shopping cart
   - Complete a checkout flow
   - Test admin panel

2. **Set up custom domain (optional):**
   - In Vercel: Settings → Domains
   - Add your domain
   - Update DNS records as instructed

3. **Enable HTTPS:**
   - Vercel automatically provides SSL
   - For self-hosting, use Let's Encrypt:
   ```bash
   sudo certbot --nginx -d lotusmart.com -d www.lotusmart.com
   ```

## Performance Optimization

1. **Enable caching headers** (in vercel.json):
```json
{
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

2. **Compress images:**
```bash
# Install sharp
pnpm add -D sharp

# Use optimized images in production
```

## Troubleshooting

### Build fails
- Check Node.js version (requires 18+)
- Clear cache: `rm -rf node_modules pnpm-lock.yaml && pnpm install`
- Check for TypeScript errors: `pnpm run build`

### 404 errors on refresh
- Ensure rewrites are configured in `vercel.json`
- For Netlify, add `_redirects` file:
  ```
  /*    /index.html   200
  ```

### Cart not persisting
- Check localStorage is enabled in browser
- Verify HTTPS is enabled (required for some features)

## Support

For deployment issues, contact:
- Email: support@lotusmart.com
- WhatsApp: +91 75210 76282

---

**Ready to deploy!** Choose your preferred method above and follow the steps.
