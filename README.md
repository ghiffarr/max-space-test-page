# Max Space - Webflow Static Export

This is a static site export from Webflow. It contains all HTML pages, CSS, JavaScript, images, fonts, and videos needed to run the getmaxspace.com website.

## Project Structure

```
/
├── index.html                 # Homepage
├── about.html                 # About page
├── careers.html               # Careers page
├── expandable-habitat.html    # Product page
├── moon.html                  # Moon page
├── thunderbird.html           # Thunderbird page
├── style-guide.html           # Style guide
├── media-use-agreement.html   # Media agreement
├── privacy-policy.html        # Privacy policy
├── terms-and-conditions.html  # Terms
├── detail_jobs.html           # Job detail template
├── detail_progress.html       # Progress detail template
├── detail_team.html           # Team detail template
├── 401.html                   # Unauthorized error page
├── 404.html                   # Not found error page
├── css/                       # Stylesheets
│   ├── normalize.css
│   ├── webflow.css
│   └── max-space.webflow.css
├── js/                        # JavaScript
│   └── webflow.js             # Webflow runtime (animations, interactions)
├── images/                    # Image assets (270 files, WebP format)
├── fonts/                     # Custom fonts (ClashGrotesk variants)
├── videos/                    # Video assets (50+ files, MP4/WebM with posters)
├── MISSING.txt                # Report of failed asset downloads
├── vercel.json                # Vercel deployment configuration
└── README.md                  # This file
```

## Deployment to Vercel

### Prerequisites
- A Vercel account
- Git repository connected (or use Vercel CLI)

### Quick Deploy

**Option 1: Using Vercel Dashboard**
1. Push this project to a GitHub/GitLab/Bitbucket repository
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project" and import your repository
4. Vercel will automatically detect this as a static site
5. Click "Deploy"

**Option 2: Using Vercel CLI**
```bash
npm i -g vercel
vercel
```

### Configuration

The `vercel.json` file includes:

- **cleanUrls**: Removes `.html` extensions from URLs (e.g., `/about` instead of `/about.html`)
- **trailingSlash**: Removes trailing slashes from URLs
- **Cache Headers**: 
  - Static assets (images, fonts, CSS, JS): Cached for 1 year (immutable)
  - Videos: Cached for 24 hours
  - HTML pages: Cached for 5 minutes (allows quick content updates)

### URL Rewriting

All internal links use relative paths and will work automatically:
- `/about.html` → `/about` (via cleanUrls)
- `/careers.html` → `/careers` (via cleanUrls)
- `/expandable-habitat.html` → `/expandable-habitat` (via cleanUrls)

## Known Issues

### Missing Assets

The following video files failed to download during the Webflow export. See `MISSING.txt` for details:
- `videos/697cfb36ca53d6c13984ebe5_Max-Space---Lunar-City-V311_mp4.mp4`
- `videos/697cfb36ca53d6c13984ebe5_Max-Space---Lunar-City-V311_poster.0000000.jpg`
- `videos/697cfb36ca53d6c13984ebe5_Max-Space---Lunar-City-V311_webm.webm`
- `videos/Max-Space---Lunar-City-V311_mp4.mp4`
- `videos/Max-Space---Lunar-City-V311_poster.0000000.jpg`
- `videos/Max-Space---Lunar-City-V311_webm.webm`

These are video variants (different formats/naming) of the same asset. If the video player can't find them, you may need to:
1. Re-export from Webflow with these assets included
2. Manually upload the video files to Vercel Blob storage and update the HTML references
3. Host videos on a CDN like Cloudinary or Bunny CDN

The rest of the site (50 video files) is complete and will work correctly.

### External Dependencies

The site loads the following external libraries from CDNs:
- Google Fonts (for font preload)
- Swiper 11 (carousel library)
- Lenis (smooth scrolling)
- Rive (animations)
- Finsweet Attributes (Webflow utility)

These are all working and included in the HTML files.

## Local Testing

To test locally before deployment:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## Performance Notes

- Total site size: ~350 MB (mostly videos)
- Static assets are fully cacheable
- Videos use modern formats (MP4 and WebM)
- Images are optimized in WebP format
- All Webflow animations and interactions are included via `webflow.js`

## Next Steps

If you want to enhance this site:

1. **Add form submissions**: Integrate with Formspree, Basin, or similar
2. **Add CMS**: Convert to Next.js with Contentful, Strapi, or similar
3. **Optimize videos**: Consider lazy loading or CDN hosting for faster delivery
4. **Add analytics**: Include Vercel Web Analytics or Google Analytics
5. **Improve SEO**: Add structured data or consider Next.js for better SSR capabilities

For now, this is a fully functional static site ready for production deployment.
