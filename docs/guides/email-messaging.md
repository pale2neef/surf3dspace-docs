# How to share surf3dspace cards via email & messaging

## Complete guide for email and messaging platforms

---

## Table of contents

1. [Quick Start overview](#quick-start-overview)
2. [Method 1: Email as HTML attachment](#method-1-email-as-html-attachment)
3. [Method 2: Email with link to hosted card](#method-2-email-with-link-to-hosted-card)
4. [Method 3: Email with embedded preview](#method-3-email-with-embedded-preview)
5. [Platform-specific instructions](#platform-specific-instructions)
6. [Messaging apps (WhatsApp, Messenger, etc.)](#messaging-apps)
7. [Troubleshooting](#troubleshooting)

---

## Quick start overview

SURF3DSPACE cards can be shared via email and messaging in multiple ways:

| Method | Best for | Recipient experience | Technical level |
|--------|----------|---------------------|-----------------|
| **HTML Attachment** | Direct download, full quality | Download & open in browser | Easy |
| **Hosted Link** | Quick sharing, no downloads | Click link, view instantly | Easiest |
| **Embedded Preview** | Professional emails, newsletters | Preview in email, click for full | Medium |

---

## Method 1: Email as HTML attachment

### ✅ **When to use this:**
- Sending to individuals or small groups.
- Recipient wants to keep/reuse the card.
- Maximum quality and offline access.
- Professional client deliveries.
- B2B communications.

### 📤 **Step-by-step instructions:**

#### **Step 1: Prepare your SURF3D card**

1. Open your customized card in the SURF3D tool.
2. Click the **"Export"** tab.
3. Click **"📥 Download HTML"** button.
4. Save the file with a clear name (e.g., `christmas-card-2025.html`).

💡 **Naming tips:**
- Use descriptive names: `birthday-sarah-2025.html`.
- Avoid spaces: use hyphens or underscores.
- Keep it short but clear.
- Include year for seasonal cards.

#### **Step 2: Compose your email**

**Gmail:**
```
1. Click "Compose" to start new email.
2. Add recipient email address.
3. Write your subject line (e.g., "🎄 Interactive Christmas Card for You!").
4. Write your message.
5. Click the paperclip icon (📎) to attach files.
6. Select your HTML file.
7. Wait for upload to complete (shows checkmark ✓).
8. Click "Send".
```

**Outlook / Outlook 365:**
```
1. Click "New email".
2. Add recipient(s).
3. Write subject and message.
4. Click "Attach file" → "Browse this computer".
5. Select your HTML file.
6. Wait for upload.
7. Click "Send".
```

**Apple mail:**
```
1. Click "Compose new message".
2. Add recipient(s).
3. Write subject and message.
4. Click the paperclip icon or drag & drop file.
5. Select your HTML file.
6. Click "Send".
```

**Thunderbird:**
```
1. Click "Write" button.
2. Add recipient and subject.
3. Click "Attach" → "File".
4. Select your HTML file.
5. Click "Send".
```

#### **Step 3: Include instructions for recipients**

**Sample email template:**

```
Subject: 🎄 Your interactive 3D Christmas card!

Hi [Name],

I've created a special interactive 3D Christmas card just for you!

To view your card:
1. Download the attached HTML file
2. Double-click the file to open it in your browser
3. Enjoy the interactive 3D experience!

The card works on all devices - desktop, tablet, and mobile.

You can also:
• Save it and view anytime (no internet needed after download)
• Share it with others
• View it on any modern browser (Chrome, Safari, Firefox, Edge)

Warm wishes,
[Your Name]

---
Created with SURF3DSPACE
www.surf3d.space
```

⚠️ **Important notes:**

- **File size:** HTML files are typically 50-500KB (very small!).
- **Email limits:** Most email providers allow up to 25MB attachments.
- **Mobile:** Recipients on mobile may need to download first, then open.
- **Some corporate emails:** May block HTML attachments for security

---

## Method 2: Email with link to hosted card

### ✅ **When to use this:**
- Sending to large groups.
- Corporate environments that block HTML attachments.
- Want to track views (via SURF3D Atelier).
- Need to update card after sending.
- Newsletter or mass email campaigns.

### 🚀 **Step-by-step instructions:**

#### **Step 1: Upload to SURF3D Atelier**

1. Visit **atelier.surf3d.space**.
2. Enter your email.
3. Click **"📤 Upload New Frame"**.
4. Select your HTML file.
5. Wait for upload confirmation.
6. **Copy your shareable link**.

You'll receive two URL options:

**Option A: Direct frame URL** (Clean, no branding)
```
https://atelier.surf3d.space/frames/abc123def456.html
```

**Option B: Branded viewer URL** (Professional presentation)
```
https://atelier.surf3d.space/frame/?id=abc123def456
```

#### **Step 2: Compose email with link**

**Sample email templates:**

**Template 1: Personal style**
```
Subject: 🎂 Happy Birthday! [Interactive Card Inside]

Hi [Name]!

I made you an interactive 3D birthday card!
Click here to view: [YOUR_LINK]

No download needed - just click and enjoy!

Best wishes,
[Your Name]
```

**Template 2: Professional style**
```
Subject: Season's Greetings from [Your Company]

Dear [Name],

We're delighted to share our interactive holiday greeting with you.

View Your Interactive Card →
[YOUR_LINK]

This card works on all devices and browsers.

Warm regards,
[Your Company]
[Your Contact Info]
```

**Template 3: Call-to-action style**
```
Subject: 🎁 You've Received an Interactive Card!

Hello [Name],

Someone special sent you an interactive 3D card!

[BUTTON: View My Card]
[YOUR_LINK]

✨ Works on desktop, tablet & mobile
🌐 No app or download required
💝 Personalized just for you

Enjoy!
```

#### **Step 3: Create a clickable button (HTML Email)**

For newsletter tools or HTML emails:

```html
<a href="YOUR_SURF3D_LINK" style="
    display: inline-block;
    padding: 15px 40px;
    background: linear-gradient(135deg, #5dd9c1 0%, #1a4d5c 100%);
    color: white;
    text-decoration: none;
    border-radius: 30px;
    font-weight: bold;
    font-size: 16px;
    box-shadow: 0 5px 15px rgba(93, 217, 193, 0.3);
    transition: transform 0.2s;
">
    🎄 View Your Interactive Card
</a>
```

---

## Method 3: Email with Embedded Preview

### ✅ **When to Use This:**
- Professional newsletters.
- Marketing campaigns.
- Want preview image in email.
- Email supports HTML (MailChimp, Constant Contact, etc.).

###  **Step-by-step instructions:**

#### **Step 1: Create a preview screenshot**

1. Open your SURF3D card
2. Take a screenshot (keyboard shortcuts):
   - **Windows:** Win + Shift + S
   - **Mac:** Cmd + Shift + 4
   - **Browser:** Right-click → "Screenshot" (Firefox)
3. Save as `card-preview.png`
4. Upload to your email marketing platform

#### **Step 2: Create embedded email content**

**For MailChimp, Constant Contact, SendGrid:**

```html
<div style="text-align: center; padding: 30px; background: #f5f5f5; border-radius: 15px;">
    <h2 style="color: #1a4d5c; margin-bottom: 20px;">
        🎄 Your interactive 3D Christmas card
    </h2>
    
    <a href="YOUR_SURF3D_LINK" target="_blank">
        <img src="card-preview.png" 
             alt="Interactive 3D Christmas card preview" 
             style="max-width: 100%; border-radius: 10px; box-shadow: 0 10px 30px rgba(0,0,0,0.2);">
    </a>
    
    <p style="margin: 20px 0; color: #333; font-size: 16px;">
        Click the image above to experience the full 3D interactive card!
    </p>
    
    <a href="YOUR_SURF3D_LINK" 
       target="_blank"
       style="display: inline-block; padding: 15px 40px; background: #5dd9c1; color: white; text-decoration: none; border-radius: 30px; font-weight: bold; margin-top: 10px;">
        View Interactive Card →
    </a>
    
    <p style="margin-top: 20px; font-size: 12px; color: #666;">
        Works on all devices • No download required
    </p>
</div>
```

#### **Step 3: Alternative - Animated GIF preview**

If you have an animated GIF export of your card:

```html
<a href="YOUR_SURF3D_LINK">
    <img src="card-animation.gif" 
         alt="Interactive Card Preview"
         style="max-width: 600px; width: 100%; border-radius: 15px;">
</a>
<p style="text-align: center;">
    <a href="YOUR_SURF3D_LINK" style="color: #5dd9c1; font-weight: bold;">
        Click to view full interactive experience →
    </a>
</p>
```

---

## 📱 Platform-specific instructions

### **Gmail** ⭐ Most popular

#### **Method A: Attachment**
1. Compose new message.
2. Click paperclip icon (📎).
3. Select HTML file.
4. Add message and send.

#### **Method B: Link in message**
1. Compose new message.
2. Type or paste your message.
3. Paste SURF3D link.
4. Gmail auto-formats as clickable link.
5. Send.

#### **Method C: Rich link preview** (Gmail automatically creates preview).
1. Paste SURF3D Atelier link.
2. Gmail may show automatic preview card.
3. Add your message.
4. Send.

**Pro tips:**
- Use ⭐ star icon to mark card emails for easy finding.
- Create email template for repeated sends.
- Use "Schedule Send" for timed delivery.

---

### **Outlook / Microsoft 365** ⭐ Business standard

#### **Attachment Method:**
```
1. New Email.
2. "Attach file" → "Browse this computer".
3. Select HTML file.
4. Add recipients and message.
5. Send.
```

#### **Link method:**
```
1. New email.
2. Type message.
3. Insert → Link (or Ctrl+K).
4. Paste SURF3D URL.
5. Add display text (e.g., "View your card").
6. OK → Send.
```

#### **Rich text with button:**
```
1. New email.
2. Insert → Quick Parts → Field.
3. Or use Insert → Hyperlink with formatted text.
4. Style as button using formatting toolbar.
5. Send.
```

**Outlook.com (Web) Specific:**
- Supports HTML attachments seamlessly.
- Link previews work automatically.
- Can format links as buttons using toolbar.

---

### **Apple Mail** ⭐ Mac & iOS default

#### **Desktop (macOS):**
```
1. File → New Message (Cmd+N).
2. Add recipient.
3. Drag & drop HTML file OR click paperclip.
4. Write message.
5. Send (Cmd+Shift+D).
```

#### **iPhone/iPad:**
```
1. Open Mail app.
2. Tap compose (✏️ icon).
3. Long-press in message → "Add attachment".
4. Navigate to HTML file (Files app).
5. Select file.
6. Add message and send.
```

**Link sharing:**
- Paste link directly - Mail auto-formats.
- Use "Add Link" option for custom text.
- Preview may show in recipient's mail.

---

### **Yahoo mail** ⭐ Popular email service

#### **Attachment:**
```
1. Compose new email.
2. Click paperclip icon.
3. "Browse" → Select HTML file.
4. Wait for upload.
5. Send.
```

#### **Link:**
```
1. Compose email.
2. Paste SURF3D link.
3. Yahoo auto-creates clickable link.
4. Send.
```

---

### **Proton Mail** ⭐ Privacy-focused email

#### **Attachment method:**
```
1. Compose.
2. Click "Attach" paperclip.
3. Select file (HTML files supported).
4. Send.
```

**Note:** HTML attachments fully supported. Recipients can download and view.

---

### **Thunderbird** ⭐ Open source email client

```
1. Write new message
2. Attach → File.
3. Select HTML file.
4. Compose message.
5. Send.
```

**Pro Tip:** Create a template for repeated card sends:
- Tools → Templates → Save as Template

---

## 💬 Messaging apps

### **WhatsApp** ⭐ Most popular messenger

#### **Method 1: Share Link** (Recommended)
```
1. Upload card to SURF3D Atelier.
2. Copy shareable link.
3. Open WhatsApp chat.
4. Paste link in message.
5. WhatsApp shows preview thumbnail.
6. Send.
```

**Preview message template:**
```
🎄 I made you an interactive 3D Christmas card!
Click to view: [YOUR_LINK]

Works on your phone - just tap the link! ✨
```

#### **Method 2: Share HTML file**
```
1. Open WhatsApp chat.
2. Tap 📎 (attach) icon.
3. Select "Document".
4. Navigate to your HTML file.
5. Select and send.
```

**Recipient instructions to include:**
```
"Tap the file, then tap 'Open' to view in your browser"
```

**WhatsApp business:**
- Same process as regular WhatsApp.
- Can save as "Quick Reply" for repeat sends.
- Add to automated greetings.

---

### **Facebook messenger** ⭐ Social messaging

#### **Share Link:**
```
1. Copy SURF3D Atelier link.
2. Open messenger chat.
3. Paste link.
4. Messenger shows automatic preview.
5. Add message.
6. Send.
```

#### **Share file:**
```
1. Open chat.
2. Click "+" icon.
3. Select "File".
4. Choose HTML file.
5. Send.
```

**Facebook Messenger shows rich preview** for SURF3D Atelier links automatically!

---

### **Instagram DM** ⭐ Visual social platform

**Link only method:**
```
1. Upload to SURF3D Atelier.
2. Copy link.
3. Open Instagram DM.
4. Paste link.
5. Add emoji/message.
6. Send.
```

⚠️ **Note:** Instagram doesn't support file attachments. Links only.

**Pro Tip:** 
- Add screenshot to your Instagram Story.
- Add "Link in Bio" or "Swipe Up" (if available).
- Point followers to SURF3D link.

---

### **Telegram** ⭐ Privacy-focused messenger

#### **Method 1: File attachment**
```
1. Open chat.
2. Click paperclip icon.
3. Select "File".
4. Choose HTML file.
5. Add caption (optional).
6. Send.
```

#### **Method 2: Link share**
```
1. Paste SURF3D link.
2. Telegram shows preview.
3. Add message.
4. Send.
```

**Telegram channels:**
- Post link with preview image.
- Pin message for visibility.
- Works great for broadcasting to many followers.

---

### **Discord** ⭐ Community platform

#### **Share in channel/DM:**
```
1. Paste SURF3D Atelier link.
2. Discord auto-generates embed preview.
3. Add message.
4. Send.
```

#### **Upload file:**
```
1. Click "+" icon or drag & drop.
2. Select HTML file.
3. Add message.
4. Send.
```

**Discord server tips:**
- Create dedicated #cards channel.
- Pin special cards for easy access.
- Use bots to auto-share (advanced).

---

### **Slack** ⭐ Business communication

#### **Share in Channel:**
```
1. Paste SURF3D link.
2. Slack shows unfurl preview.
3. Add context message.
4. Post.
```

#### **Direct message:**
```
1. Open DM with team member.
2. Paste link or attach HTML file.
3. Send.
```

**Slack integration ideas:**
- Automated birthday cards via workflow.
- Celebration channel for achievements.
- Client cards in project channels.

---

### **Microsoft Teams** ⭐ Enterprise collaboration

#### **Share Link:**
```
1. Open chat or channel.
2. Paste SURF3D link.
3. Teams shows preview card.
4. Add message.
5. Post.
```

#### **Attach file:**
```
1. Click paperclip icon.
2. "Upload from my computer".
3. Select HTML file.
4. Add message.
5. Send.
```

**Teams features:**
- Pin important cards to channel.
- Add to Files tab for permanent access.
- Share in meetings via chat.

---

### **iMessage** ⭐ Apple ecosystem

#### **iPhone/iPad:**
```
1. Open Messages.
2. Select conversation.
3. Tap "+" icon.
4. Select file OR paste link.
5. Send.
```

#### **Mac:**
```
1. Open Messages.
2. Select conversation.
3. Drag & drop HTML file OR paste link.
4. Send.
```

**iMessage shows rich previews** for SURF3D Atelier links!

---

### **Signal** ⭐ Private messenger

```
1. Open chat.
2. Tap paperclip (📎).
3. Select "File".
4. Choose HTML file OR paste link.
5. Send.
```

Signal supports both methods seamlessly.

---

### **SMS / Text message** ⭐ universal use

**Link only** (file attachments not supported):
```
1. Open text message.
2. Paste SURF3D Atelier short link.
3. Add message: "Tap to view your card!"
4. Send.
```

**Pro tip:** Use URL shortener for cleaner look:
- bit.ly
- tinyurl.com
- Or SURF3D's built-in short links (if available)

---

## Best practices

### **Email subject lines that work:**

✅ **Good examples:**
- "🎄 Your Interactive Christmas Card is Here!"
- "🎂 Happy Birthday! [Click to View Your Card]"
- "💝 Someone Sent You an Interactive Card"
- "Season's Greetings from [Your Name/Company]"

❌ **Avoid:**
- Generic subjects: "File attached", "Link"
- All caps: "OPEN THIS NOW!!!"
- Spam triggers: "FREE", "CLICK HERE", "$$$"

### **Message body best practices:**

1. **Keep it short** - 3-5 sentences max.
2. **Clear call-to-action** - "Click to view", "Download to open".
3. **Set expectations** - "Works on all devices", "No app needed".
4. **Personal touch** - Use recipient's name, add personal message.
5. **Instructions** - Brief steps if sending attachment.

### **Timing tips:**

- **Personal cards:** Send 1-2 days before event.
- **Business cards:** Weekday mornings (9-11am).
- **Holiday cards:** 1 week before holiday.
- **Birthday cards:** Morning of birthday (time zones!).

---

## Troubleshooting

### **Problem: email bounces or rejected**

**Causes:**
- Recipient's email full.
- Email provider blocking HTML files.
- File size too large.
- Spam filters triggered.

**Solutions:**
✅ Use link method instead of attachment
✅ Compress HTML file (if possible)
✅ Send from verified email address
✅ Ask recipient to check spam folder
✅ Use SURF3D Atelier hosting

---

### **Problem: HTML file won't attach**

**Causes:**
- Email client blocking HTML for security.
- Corporate policy restrictions.
- File corrupted.

**Solutions:**
✅ Rename file to .txt temporarily (recipient renames back)
✅ ZIP the HTML file first
✅ Use link sharing instead
✅ Try different email client
✅ Upload to SURF3D Atelier and share link

---

### **Problem: recipient can't open HTML file**

**Causes:**
- Mobile device doesn't know how to open HTML.
- Security settings blocking.
- File downloaded incorrectly.

**Solutions:**
✅ Provide clear instructions: "Tap file, select 'Open in Browser'"
✅ Send them direct SURF3D Atelier link instead
✅ Suggest specific browser (Chrome, Safari)
✅ Check if file downloaded completely

**Instructions for recipients:**

**Mobile (Android):**
```
1. Download the HTML file.
2. Tap the file in Downloads.
3. Select "Chrome" or "Browser".
4. Enjoy your card!
```

**Mobile (iOS):**
```
1. Tap the HTML file.
2. Tap the share icon.
3. Select "Open in Safari".
4. View your interactive card!
```

**Desktop:**
```
1. Save the HTML file.
2. Double-click to open.
3. Opens in default browser.
4. That's it!
```

---

### **Problem: Link preview not showing**

**Causes:**
- Platform doesn't support previews.
- Link not recognized.
- Privacy settings.

**Solutions:**
✅ Use SURF3D Atelier branded URL (better preview support)
✅ Add a screenshot manually
✅ Test link in different platform
✅ Ensure link is complete (https://)

---

### **Problem: Corporate email blocks links**

**Causes:**
- Security policies.
- External link restrictions.
- Unknown domain flagged

**Solutions:**
✅ Request IT whitelist surf3d.space domains
✅ Send as attachment instead
✅ Use company-approved file sharing (Dropbox, Google Drive)
✅ Share QR code that links to card

---

## Delivery tracking

### **Using SURF3D Atelier analytics** (coming soon)

When you host cards on SURF3D Atelier:
- Track views and opens.
- See geographic data.
- Monitor device types.
- Engagement metrics.

### **Email tracking tools:**

**For professional use:**
- MailChimp - tracks opens, clicks
- SendGrid - delivery analytics
- Constant Contact - engagement reports

**For personal use:**
- Gmail - Read receipts (if recipient allows).
- Outlook - Read receipts.
- Third-party: Mailtrack, Yesware.

---

## Templates & examples

### **Birthday Card Email:**

```
Subject: 🎂 Happy Birthday, [Name]!

Hi [Name]!

Happy Birthday! 🎉

I made you something special - an interactive 3D birthday card!

View Your Card → [YOUR_LINK]

Hope your day is as amazing as you are!

Best wishes,
[Your Name]

P.S. The card works on any device - just click and enjoy!
```

---

### **Christmas card email:**

```
Subject: 🎄 Merry Christmas from [Your Name/Family]!

Dear Friends and Family,

Wishing you a magical holiday season!

We've created an interactive Christmas card for you:
[YOUR_LINK]

May your holidays be filled with joy, love, and wonderful memories.

Warmest wishes,
[Your Name/Family]

---
View on any device • No download required
```

---

### **Business card email:**

```
Subject: Let's Connect - [Your Name]

Hi [Name],

It was great meeting you at [Event/Meeting]!

I'd love to stay in touch. Here's my interactive business card:
[YOUR_LINK]

Feel free to reach out anytime.

Best regards,
[Your Name]
[Your Title]
[Your Company]

P.S. Save my card for quick access to all my contact info!
```

---

### **Thank You card Email:**

```
Subject: Thank You! 💙

Dear [Name],

Thank you so much for [reason]!

I wanted to send you something special:
[YOUR_LINK]

Your [kindness/support/help] means the world to me.

Grateful,
[Your Name]
```

---

## QR code integration

### **Create QR code for your card:**

**Free QR code generators:**
- qr-code-generator.com
- qrcode-monkey.com
- qr.io

**Steps:**
1. Copy your SURF3D Atelier link
2. Visit QR code generator
3. Paste link
4. Customize design (optional)
5. Download QR code image
6. Include in email as image.

**Use cases:**
- Print in greeting cards
- Include in email signature
- Add to physical invitations
- Business networking events.

---

## ✅ Pre-send checklist

Before hitting send, verify:

- [ ] Link works (test in private browser)
- [ ] File downloads correctly (if attachment)
- [ ] Spelling and grammar checked
- [ ] Recipient name spelled correctly
- [ ] Subject line is clear and engaging
- [ ] Instructions included (if needed)
- [ ] Mobile-friendly (test on phone)
- [ ] Professional tone (for business)
- [ ] Personal touch included
- [ ] Call-to-action is clear

---

## What's next?

Now that you know how to share via email and messaging, explore:

- [Website embedding guide](./embed-on-website.md)
- [Social media sharing guide](./social-media.md)


---

## Help

**Free Support:**
-  Documentation: documentation.surf3d.space
-  AI Support: surf3d.net
-  Email: info@surf3d.space (48hr response).

**Premium Support:**
-  Priority email (48hr response)
-  Video support (coming soon)
-  Custom AI assistance (coming soon).

Available for customers of surf3d.space with pro & commercial licence tier.


---

**Created with 💙 by surf3dspace**

Last Updated: November 23, 2025
Version: 1.0

---

© 2025 SURF3DSPACE | [Privacy Policy](https://surf3d.space/privacy) | [Terms of Service](https://surf3d.space/terms) | [Contact](mailto:info@surf3d.space)
Last Updated: November 23, 2025 | Version 1.0