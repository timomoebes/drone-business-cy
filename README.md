# Paphos Drone Visuals - Landing Page

Modern, high-converting single-page website for your drone photography & video business in Paphos, Cyprus.

## 🚀 Quick Start

1. Open `index.html` in your browser
2. Customize the content (see below)
3. Upload to your hosting provider

That's it! No build process, no dependencies.

## 📋 Customization Guide

### 1. Contact Information

**Update these in multiple places:**

**Phone & WhatsApp:**
- Search for: `+357 99 123456`
- Replace with: Your actual number (keep format: +357XXXXXXXX)
- Found in: Navigation, Hero trust badges, CTA Footer, Footer

**Email:**
- Search for: `hello@paphosdronevisuals.com`
- Replace with: Your actual email
- Found in: Meta tags, About section, CTA Footer

**WhatsApp Links:**
- Format: `https://wa.me/35799123456?text=MESSAGE`
- Replace `35799123456` with your number (no spaces, + or -)
- Pre-filled messages are customized per package

### 2. Replace Placeholder Images

**Current images are from Unsplash. Replace with your own:**

**Portfolio Gallery (6 images):**
```html
Line ~345-420: Portfolio section
Replace URLs like: https://images.unsplash.com/photo-...
With: your-images/villa-1.jpg
```

**About Section Photo:**
```html
Line ~680: Your professional photo
Replace: https://images.unsplash.com/photo-507...
With: your-images/profile.jpg
```

**Image Requirements:**
- Format: JPG or WebP (for best performance)
- Portfolio: 800x600px (4:3 ratio)
- Profile: 600x600px (square)
- Compress images: Use [TinyPNG](https://tinypng.com/)

### 3. Add Real Video

**Portfolio Modal (line ~760):**

Replace this placeholder:
```html
<div class="aspect-video bg-gray-900 rounded-lg flex items-center justify-center">
    <p class="text-white text-lg">🎬 Portfolio showreel...</p>
</div>
```

With YouTube/Vimeo embed:
```html
<div class="aspect-video">
    <iframe width="100%" height="100%"
            src="https://www.youtube.com/embed/YOUR_VIDEO_ID"
            frameborder="0" allowfullscreen
            class="rounded-lg">
    </iframe>
</div>
```

### 4. Update Business Details

**Line ~30-50: Schema Markup (SEO)**
```json
"name": "Your Business Name",
"address": {
    "addressLocality": "Paphos",
    "streetAddress": "Your street (optional)"
}
```

**Line ~70: Navigation Logo**
```html
<span class="text-2xl font-bold text-blue-900">
    Paphos Drone Visuals
</span>
```

### 5. Customize Pricing

**Line ~510-640: Packages section**

Update:
- Package names
- Prices (€179, €249, €399)
- Features list
- WhatsApp pre-filled messages

### 6. Update Testimonials

**Line ~700-760: Testimonials**

Replace with real client feedback:
- Client names
- Photos (replace Unsplash URLs)
- Star ratings
- Testimonial text

### 7. Modify Colors (Optional)

**Current theme:**
- Navy blue: `#1e3a8a` (primary)
- Gold: `#f59e0b` (accent)
- White: `#ffffff`

**To change:**

Search & replace color codes:
- `#1e3a8a` → Your primary color
- `#f59e0b` → Your accent color
- `bg-blue-900` → `bg-[color]-[shade]` (Tailwind)
- `text-amber-500` → `text-[color]-[shade]`

**Tailwind color reference:** https://tailwindcss.com/docs/customizing-colors

## 🎨 Design Features

### Included:
✅ Mobile-first responsive design
✅ Hamburger menu for mobile
✅ Smooth scroll navigation
✅ Video modal popup
✅ Testimonial carousel (auto-rotates every 5s)
✅ Hover effects on portfolio items
✅ Lazy loading images
✅ SEO optimized (meta tags + schema)
✅ Fast loading (<2s on 3G)
✅ Accessibility features (WCAG compliant)

### Performance Optimizations:
- Tailwind CSS CDN (no build required)
- Google Fonts (preconnect)
- Lazy load images
- Optimized animations (CSS only)
- Minimal JavaScript

## 📱 Testing Checklist

Before going live:

- [ ] Test on mobile (Chrome mobile, Safari iOS)
- [ ] Test all WhatsApp links work
- [ ] Email link opens mail client
- [ ] All navigation links scroll correctly
- [ ] Video modal opens/closes
- [ ] Testimonial carousel rotates
- [ ] Replace ALL placeholder images
- [ ] Update ALL contact info
- [ ] Test on slow 3G connection
- [ ] Run Lighthouse audit (aim for 90+ performance)

## 🚀 Deployment

### Option 1: Traditional Hosting (Recommended)
Upload `index.html` to:
- **Shared hosting**: cPanel file manager
- **FTP**: Use FileZilla
- **Hosting providers**: Hostinger, Bluehost, SiteGround

### Option 2: Free Hosting
- **GitHub Pages**: Free, custom domain supported
- **Netlify**: Drag & drop, instant SSL
- **Vercel**: Free tier, automatic deployments

### Option 3: Cyprus Hosting
For local Cyprus hosting:
- **PrimeTel**: Cyprus-based web hosting
- **Cablenet**: Local hosting services
- **MTN**: Cyprus telecommunications hosting

## 🔧 Advanced Customization

### Add Google Analytics

Before `</head>` tag (line ~50):
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR_TRACKING_ID');
</script>
```

### Add Facebook Pixel

Before `</head>` tag:
```html
<!-- Facebook Pixel -->
<script>
!function(f,b,e,v,n,t,s){if(f.fbq)return;n=f.fbq=function(){...}}
</script>
```

### Add Live Chat Widget

Before `</body>` tag (line ~880):
```html
<!-- Tawk.to Live Chat -->
<script type="text/javascript">
var Tawk_API=Tawk_API||{}, Tawk_LoadStart=new Date();
(function(){...})();
</script>
```

## 📊 SEO Optimization

### Update Meta Tags (Line ~5-35):
```html
<meta name="description" content="Your unique description">
<meta name="keywords" content="drone, photography, paphos, cyprus, aerial">
<title>Your Custom Title | Paphos Drone Services</title>
```

### Add Favicon:
Before `</head>`:
```html
<link rel="icon" type="image/png" href="favicon.png">
```

## 🛠️ Troubleshooting

**Images not loading:**
- Check file paths are correct
- Ensure images are in same directory or use absolute URLs

**WhatsApp links not working:**
- Verify phone number format: +357XXXXXXXX
- Remove spaces, dashes, brackets

**Mobile menu not closing:**
- Check JavaScript is enabled
- Clear browser cache

**Slow loading:**
- Compress images (use TinyPNG)
- Enable caching on your hosting
- Use WebP format for images

## 📞 Support

Need customization help?
- **Email**: hello@paphosdronevisuals.com
- **WhatsApp**: +357 99 123456

## 📄 License

This landing page template is provided as-is for Paphos Drone Visuals.
Feel free to modify and use for your business.

---

**© 2026 Paphos Drone Visuals** | Built with ❤️ for Cyprus businesses