# How to embed surf3dspace cards on your website

## Complete guide for website integration

---

## Table of contents

1. [Quick Start overview](#quick-start-overview)
2. [Method 1: Upload HTML file to your server](#method-1-upload-html-file-to-your-server)
3. [Method 2: Use SURF3D Atelier hosting](#method-2-use-surf3dspace-atelier-hosting)
4. [Method 3: Embed as Iframe](#method-3-embed-as-iframe)
5. [Platform-specific instructions](#platform-specific-instructions)
6. [Troubleshooting](#troubleshooting)

---

## Quick start overview

SURF3D cards are **standalone HTML files** that work on any website. You have three main options:

| Method | Best For | Difficulty | Hosting required |
|--------|----------|------------|------------------|
| **Upload HTML** | Full control, custom domains | Easy | Yes (your server) |
| **Atelier Hosting** | Quick sharing, no technical skills | Easiest | No (we host it) |
| **Iframe Embed** | Integration into existing pages | Medium | Either option |

---

## Method 1: Upload HTML file to your server

### ✅ **When to use this:**
- You have your own website/server.
- You want complete control.
- You need custom domain (e.g., yoursite.com/christmas-card).
- Commercial use with your branding.

### 📤 **Step-by-step instructions:**

#### **Step 1: Download your surf3dspace card**

1. Open your customized card in the surf3dspace tool.
2. Click the **"Export"** tab.
3. Click **"📥 Download HTML"** button.
4. Save the file (e.g., `christmas-card-3d.html`).

#### **Step 2: Upload to your server**

**Option A: Via WordPress Media library** (Quick method)

```
1. Log into WordPress admin.
2. Go to Media > Add new.
3. Upload the HTML file.
4. Copy the URL from the uploaded file.
5. Share this URL directly.
```

**Option B: Via cPanel file manager**

```
1. Log into your cPanel.
2. Go to "File Manager".
3. Navigate to public_html folder.
4. Click "Upload" button.
5. Select your HTML file.
6. Wait for upload to complete.
7. Set permissions to 644 (usually automatic).
```

⚠️ **Note:** Some WordPress hosts block HTML file uploads for security. If this happens, use FTP or rename to `.txt` temporarily.

**Option C: Via FTP/SFTP** (recommended for large files)

```
1. Open your FTP client (FileZilla, Cyberduck, etc.).
2. Connect to your server.
3. Navigate to your public directory:
   - Usually: /public_html/ or /www/ or /htdocs/
4. Create a folder (optional): /cards/ or /3d-content/
5. Upload the HTML file
6. Your URL will be: https://yoursite.com/cards/christmas-card-3d.html
```
#### **Step 3: Test your upload**

1. Open your browser.
2. Navigate to the URL: `https://yoursite.com/cards/christmas-card-3d.html`
3. Verify:
   - ✅ 3D content loads properly
   - ✅ Interactions work (rotation, snow, etc.)
   - ✅ Mobile responsive
   - ✅ No console errors (F12 to check).

---

## Method 2: Use surf3dspace Atelier hosting

### ✅ **When to use this:**
- You don't have a website/server.
- You want instant sharing.
- You're selling on Payhip, Gumroad, Etsy.
- You need temporary hosting.

### **Step-by-step Instructions:**

#### **Step 1: Upload to surf3dspace Atelier**

1. Visit **atelier.surf3d.space**
2. Enter your email (saved for 30 days).
3. Click **"📤 Upload new frame"**.
4. Select your HTML file or drag & drop.
5. Wait for upload confirmation.

#### **Step 2: Get your shareable links**

After upload, you'll receive:

** Direct frame URL** (Clean, no branding)
```
https://atelier.surf3d.space/frames/abc123def456.html
```
Perfect for: Direct sharing, email attachments, download links.

** Branded viewer URL** (With surf3dspace interface)
```
https://atelier.surf3d.space/frame/?id=abc123def456
```
Perfect for: Professional presentation, analytics tracking, social media links.

#### **Step 3: Share your links**

You can now:
- ✅ Share links on social media.
- ✅ Add to your Payhip/Gumroad products.
- ✅ Email directly to clients.
- ✅ Embed in websites (see Method 3).

---

## Method 3: Embed as iframe

### **When to use this:**
- Integrating into existing web pages.
- Adding to blog posts.
- Portfolio showcases.
- Product demonstrations.

### **Iframe embed codes**

After uploading your file (Method 1 or 2), use these embed codes:

#### **Option A: Fixed size iframe**

```html
<iframe 
    src="https://yoursite.com/cards/christmas-card-3d.html" 
    width="800" 
    height="600" 
    frameborder="0" 
    allowfullscreen 
    style="border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.2);">
</iframe>
```

**Customize:**
- Change `width="800"` to your desired width (px).
- Change `height="600"` to your desired height (px).
- Adjust `border-radius` for corner rounding.
- Modify `box-shadow` for depth effect.

#### **Option B: Responsive iframe** (recommended)

```html
<div style="position: relative; width: 100%; padding-bottom: 75%; overflow: hidden; border-radius: 15px;">
    <iframe 
        src="https://yoursite.com/cards/christmas-card-3d.html" 
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: none;" 
        allowfullscreen>
    </iframe>
</div>
```

**Aspect ratio guide:**
- `padding-bottom: 75%` = 4:3 aspect ratio (800×600).
- `padding-bottom: 56.25%` = 16:9 aspect ratio (1920×1080).
- `padding-bottom: 100%` = 1:1 square (1080×1080).
- `padding-bottom: 125%` = 4:5 aspect ratio (1080×1350).

To calculate: `(height ÷ width) × 100 = padding-bottom %`

#### **Option C: surf3dspace Atelier iframe** (with branding)

```html
<iframe 
    src="https://atelier.surf3d.space/frame/?id=YOUR_FRAME_ID&embed=1" 
    width="800" 
    height="600" 
    frameborder="0" 
    allowfullscreen 
    style="border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.2);">
</iframe>
```

Replace `YOUR_FRAME_ID` with your actual frame ID.

---

## Platform-specific instructions

### **WordPress** ⭐ most popular

#### **Method A: Custom HTML block** (WordPress 5.0+)

1. Edit your page/post in WordPress.
2. Click the **[+]** button to add a block.
3. Search for **"Custom HTML"** or **"HTML"**.
4. Paste your iframe code.
5. Click **"Preview"** to test.
6. Click **"Publish"** or **"Update"**.

**Visual guide:**
```
WordPress editor
    ↓
[+] Add block
    ↓
Search: "Custom HTML"
    ↓
Paste iframe code
    ↓
Preview → Publish
```

#### **Method B: Text widget** (sidebar/footer)

1. Go to **Appearance → Widgets**.
2. Find **"Custom HTML"** widget.
3. Drag to your desired widget area.
4. Paste iframe code.
5. Save.

#### **Method C: Shortcode** (For developers)

Add to your theme's `functions.php`:

```php
function surf3d_embed_shortcode($atts) {
    $atts = shortcode_atts(array(
        'url' => '',
        'width' => '800',
        'height' => '600'
    ), $atts);
    
    return '<iframe src="' . esc_url($atts['url']) . '" width="' . esc_attr($atts['width']) . '" height="' . esc_attr($atts['height']) . '" frameborder="0" allowfullscreen style="border-radius: 15px;"></iframe>';
}
add_shortcode('surf3d', 'surf3d_embed_shortcode');
```

Then use in posts:
```
[surf3d url="https://yoursite.com/card.html" width="800" height="600"]
```

---

### **Wix** ⭐ Popular website builder

#### **Step-by-step:**

1. Log into your Wix account.
2. Open your website in the **Editor**.
3. Click the **[+]** button (Add Elements).
4. Select **"Embed"** → **"Embed a Widget"** → **"Custom Embeds"**.
5. Choose **"Embed a Site"** or **"iFrame"**.
6. Paste your iframe code OR just the URL.
7. Resize the element to fit your design.
8. Click **"Publish"**.

**Pro Tip:** Use the "Embed HTML" option for more control:
```html
<html>
<body>
<iframe 
    src="YOUR_URL_HERE" 
    width="100%" 
    height="600" 
    frameborder="0">
</iframe>
</body>
</html>
```

---

### **Shopify** ⭐ E-commerce platform

#### **Method A: In product description**

1. Go to **Products** → Select your product.
2. In the **Description** field, click **"Show HTML"** (`< >` button).
3. Paste your iframe code.
4. Click **"Save"**.

#### **Method B: Custom page**

1. Go to **Online Store** → **Pages**.
2. Create or edit a page.
3. Click **"Show HTML"** (`< >` button).
4. Paste your iframe code.
5. Save and publish.

#### **Method C: Using Custom Liquid** (advanced).

1. Go to **Online store** → **Themes** → **Actions** → **Edit code**,
2. Find your desired template file (e.g., `page.liquid`),
3. Add your iframe code where needed,
4. Save.

⚠️ **Shopify note:** Some themes block iframes. Test in multiple browsers.

---

### **Squarespace** ⭐ Popular website builder

#### **Step-by-step:**

1. Edit your page in Squarespace,
2. Click an **"Insert point"** (between sections),
3. Select **"Code"** block,
4. Paste your iframe code
5. Click **"Apply"**,
6. Save and publish.

**Alternative: Embed block**
```
Insert point → 
Choose "Embed" → 
Paste URL or iframe code → 
Apply.
```

---

### **HTML/CSS websites** ⭐ Custom coded sites

#### **Direct integration:**

Simply paste the iframe code where you want it in your HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My surf3dspace card</title>
</head>
<body>
    <h1>Check out my interactive 3D card!</h1>
    
    <!-- surf3dspace card embed -->
    <div style="max-width: 1200px; margin: 40px auto; padding: 0 20px;">
        <iframe 
            src="https://yoursite.com/cards/christmas-card-3d.html" 
            width="100%" 
            height="600" 
            frameborder="0" 
            allowfullscreen 
            style="border-radius: 15px; box-shadow: 0 20px 60px rgba(0,0,0,0.3);">
        </iframe>
    </div>
    
    <p>Created with surf3dspace</p>
</body>
</html>
```

---

### **Webflow** ⭐ Visual web design tool

#### **Step-by-step:**

1. Open your Webflow project.
2. Drag an **"Embed"** element onto your page.
3. Click the **Embed** element to edit.
4. Paste your iframe code.
5. Save and publish.

**Styling in Webflow:**
- Use Webflow's visual editor to style the container.
- Set width: 100% for responsive.
- Add padding and margins as needed.

---

### **Wix studio** (Advanced Wix)

1. Add a **"Custom element"**.
2. Choose **"iFrame"**.
3. Enter your surf3dspace URL.
4. Configure dimensions.
5. Style using Wix Studio tools.

---

### **Ghost** ⭐ blogging platform

#### **In post/page:**

```markdown
Your text here...

```html
<iframe src="https://yoursite.com/card.html" width="800" height="600" frameborder="0"></iframe>
```

More text here...
```

Or use Ghost's HTML card:
1. Click **[+]** to add card.
2. Select **"HTML"**.
3. Paste iframe code.
4. Publish.

---

### **Medium** ❌ Limited support

Unfortunately, Medium does NOT support iframe embeds for security reasons.

**Alternative:** 
- Add a screenshot of your card.
- Include a text link: "View interactive version: [your URL]".
- Use the "Embed" feature for supported platforms only.

---

### **Notion** ⭐ Workspace platform

#### **Step-by-step:**

1. Type `/embed` in your Notion page.
2. Paste your surf3dspace Atelier URL (the full page URL, not iframe code).
3. Press **Enter**.
4. Notion will create an embed preview.
5. Resize as needed.

**Alternative:**
```
Type: /embed
Paste: https://atelier.surf3d.space/frame/?id=YOUR_ID
Press Enter
```

---

### **Webnode** ⭐ Website builder

1. Edit your page.
2. Add **"Widget"** element.
3. Choose **"HTML code"**.
4. Paste iframe code.
5. Save and publish.

---

### **Weebly** ⭐ Website builder

1. Drag **"Embed Code"** element onto page.
2. Click **"Edit Custom HTML"**.
3. Paste iframe code.
4. Click **"Publish"**.

---

### **Blogger** ⭐ Google's blogging platform

1. Create or edit a post.
2. Switch to **HTML view** (top-left toggle).
3. Paste your iframe code where you want it.
4. Switch back to **Compose view** to see preview.
5. Publish.

---

### **Joomla** ⭐ CMS platform

1. Edit article/page.
2. Toggle to **Code Editor** (usually `< >` button).
3. Paste iframe code.
4. Save and publish.

**Plugin Alternative:** Install "Sourcerer" plugin for easier HTML embedding.

---

### **Drupal** ⭐ CMS platform

1. Enable **"Full HTML"** text format (if not already enabled).
2. Edit node/page.
3. Change text format to **"Full HTML"**.
4. Paste iframe code.
5. Save.

---

### **Carrd** ⭐ Simple landing pages

1. Add an **"Embed"** element.
2. Choose **"Code"**.
3. Select **"Inline"** (not modal).
4. Paste iframe code.
5. Style and position.
6. Publish.

---

### **Webador** ⭐ website builder

1. Add **"HTML"** block.
2. Paste iframe code.
3. Adjust sizing.
4. Publish.

---

## Styling your embedded card

### **CSS enhancements:**

```html
<style>
.surf3d-container {
    max-width: 1200px;
    margin: 60px auto;
    padding: 0 20px;
}

.surf3d-wrapper {
    position: relative;
    width: 100%;
    padding-bottom: 75%; /* 4:3 aspect ratio */
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 
        0 20px 60px rgba(0, 0, 0, 0.3),
        0 0 0 1px rgba(255, 255, 255, 0.1);
    background: linear-gradient(135deg, #0a1929 0%, #1a4d5c 100%);
}

.surf3d-iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: none;
}

/* Mobile optimization */
@media (max-width: 768px) {
    .surf3d-wrapper {
        padding-bottom: 100%; /* Square on mobile */
        border-radius: 10px;
    }
}

/* Hover effect (optional) */
.surf3d-wrapper:hover {
    box-shadow: 
        0 30px 80px rgba(0, 0, 0, 0.4),
        0 0 0 1px rgba(93, 217, 193, 0.3);
    transform: translateY(-5px);
    transition: all 0.3s ease;
}
</style>

<div class="surf3d-container">
    <div class="surf3d-wrapper">
        <iframe 
            src="YOUR_URL_HERE" 
            class="surf3d-iframe"
            allowfullscreen>
        </iframe>
    </div>
</div>
```

---

## Troubleshooting

### **Problem: iframe not showing**

**Possible causes:**
1. ❌ **Wrong URL** → Double-check the src= URL.
2. ❌ **HTTPS required** → Ensure your site uses HTTPS if embedding from HTTPS.
3. ❌ **Blocked by Theme** → Some themes block iframes.
4. ❌ **Content Security policy** → Server blocking external iframes

**Solutions:**
- Verify URL in new browser tab.
- Check browser console (F12) for errors.
- Try different embed method (upload file instead).
- Contact your hosting provider about CSP settings
.
---

### **Problem: iframe too small/large**

**Solutions:**
- Adjust `width` and `height` attributes.
- Use responsive embed (Method 3, Option B).
- Test on different devices.
- Use browser DevTools to inspect dimensions.

---

### **Problem: not responsive on mobile**

**Solutions:**
- Use responsive iframe code (padding-bottom method).
- Add viewport meta tag to your page:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
- Set `width: 100%` on container.
- Test with browser mobile emulator.

---

### **Problem: Three.js not loading**

**Possible causes:**
1. ❌ **CDN Blocked** → Firewall or ad-blocker.
2. ❌ **Wrong Path** → Three.js file path incorrect.
3. ❌ **CORS Issues** → Cross-origin restrictions.

**Solutions:**
- Check browser console for errors.
- Ensure Three.js CDN is accessible.
- Use SURF3D Atelier hosting (handles this automatically).
- Update to latest Three.js version.

---

### **Problem: mixed content warning**

**Cause:** 
Your HTTPS site trying to load HTTP content.

**Solution:**
- Ensure all URLs use HTTPS://
- Update iframe src-element to HTTPS
- Check three.js CDN uses HTTPS.

---

### **Problem: iframe blocked by browser**

**Causes:**
- Safari strict iframe restrictions.
- Browser privacy settings.
- Ad-blockers.

**Solutions:**
- Add `sandbox="allow-scripts allow-same-origin"` to iframe.
- Whitelist your domain in ad-blocker.
- Test in different browsers.

---

## Performance optimization

### **Best practices:**

1. **Lazy loading** (load iframe only when visible):
```html
<iframe 
    src="YOUR_URL" 
    loading="lazy"
    width="800" 
    height="600">
</iframe>
```

2. **Preload critical assets:**
```html
<link rel="preconnect" href="https://atelier.surf3d.space">
<link rel="preload" href="https://cdn.jsdelivr.net/npm/three@0.157.0/build/three.min.js" as="script">
```

3. **Optimize canvas size:**
- Don't use larger dimensions than needed.
- Recommended: 800×600 for desktop, auto-scale for mobile.
- Max recommended: 1920×1080.

---

## Testing checklist

Before going live, test:

- [ ] Desktop browsers (Chrome, Firefox, Safari, Edge)
- [ ] Mobile browsers (iOS Safari, Chrome Mobile)
- [ ] Tablet devices (iPad, Android tablets)
- [ ] Different screen sizes (use browser DevTools)
- [ ] Loading speed (should load in <3 seconds)
- [ ] Interactions work (rotation, snow, animations)
- [ ] No console errors (F12 → Console tab)
- [ ] HTTPS works properly
- [ ] Responsive layout adjusts correctly
- [ ] Fallback content if iframe fails

---

## Quick reference: embed code generator

**Step 1:** Choose your hosting:
- [ ] My own server: `https://mysite.com/path/to/card.html`
- [ ] SURF3D Atelier: `https://atelier.surf3d.space/frames/YOUR_ID.html`

**Step 2:** Choose embed type:
- [ ] Fixed size: Use Option A
- [ ] Responsive: Use Option B (recommended)
- [ ] With branding: Use Option C

**Step 3:** Copy code, paste into your website builder's HTML area.

**Step 4:** Test on mobile and desktop.

**Step 5:** Publish! 

---

## Help

**Free support:**
- 📚 Documentation: documentation.surf3d.space
- 💬 AI Support: surf3d.net
- 📧 Email: info@surf3d.space (48hr response).

**Premium support:**
- Priority email (24hr response)
- Video support (coming soon)
- AI custom implementation assistance (coming soon).

Available for atelier.surf3d.space customers with Pro & Commercial tier.

---

## What's Next?

Now that you know how to embed on websites, explore:

- [Social media sharing guide](./social-media.md)
- [Email & messaging guide](./email-messaging.md)


---

**Created with 💙 by surf3dspace**

---

© 2025 SURF3DSPACE | [Privacy Policy](https://surf3d.space/privacy) | [Terms of Service](https://surf3d.space/terms) | [Contact](mailto:info@surf3d.space)
Last Updated: November 23, 2025 | Version 1.0
Version: 1.0
