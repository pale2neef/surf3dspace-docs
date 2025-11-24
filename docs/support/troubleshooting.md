# Troubleshooting

Common issues and solutions for SURF3D products.

## General issues

### Card not loading

**Symptoms:** Blank screen or loading forever.

**Solutions:**
1. Clear browser cache (Ctrl+Shift+Delete).
2. Try a different browser (Chrome, Firefox, Safari).
3. Disable browser extensions/ad-blockers.
4. Check internet connection.
5. Ensure JavaScript is enabled
.
### File won't open

**Symptoms:** Download works but file won't open.

**Solutions:**
- **Desktop:** Double-click to open in default browser.
- **Mobile (iOS):** Tap file → Share → Open in Safari.
- **Mobile (Android):** Tap file → Select Chrome/Browser
- Right-click → Open With → Choose browser.

### 3D Effects not working

**Symptoms:** Card displays but no 3D/animations.

**Solutions:**
1. Update your browser to latest version.
2. Enable WebGL in browser settings..
3. Update graphics drivers.
4. Try incognito/private mode.
5. Check if WebGL is supported: [webglreport.com](https://webglreport.com).

## Customization issues

### Changes not saving

**Solutions:**
1. Click "Apply" or "Save" button after changes.
2. Wait for confirmation message.
3. Check browser console (F12) for errors.
4. Ensure you're editing the correct file.
5. Don't close browser before download completes.

### Export button not working

**Solutions:**
1. Disable pop-up blockers.
2. Allow downloads in browser settings.
3. Check available disk space.
4. Try "Save As" instead.
5. Use different browser.

### Custom colors not applying

**Solutions:**
1. Enter valid hex codes (#5dd9c1).
2. Click outside color picker to apply.
3. Refresh preview after changes.
4. Check if theme override is enabled.

## Embedding issues

### iframe not showing.

**Possible Causes:**
- Wrong URL in src attribute.
- HTTPS/HTTP mismatch.
- Content Security Policy blocking.
- Theme blocking iframes.

**Solutions:**
1. Verify URL works in new tab.
2. Ensure both sites use HTTPS.
3. Check browser console (F12) for errors.
4. Try different embed method.
5. Contact hosting provider about CSP.

### iframe too small/large

**Solutions:**
1. Adjust width/height attributes.
2. Use responsive embed code.
3. Test on different devices.
4. Use percentage-based sizing.
5. Check parent container CSS.

### Mobile display issues

**Solutions:**
1. Use viewport meta tag: `<meta name="viewport" content="width=device-width">`
2. Use responsive iframe code.
3. Test in mobile emulator.
4. Adjust canvas size settings.
5. Enable touch controls.

## Email issues

### HTML attachment blocked

**Solutions:**
1. Rename to .txt, recipient renames back.
2. ZIP the HTML file.
3. Use link sharing instead (SURF3D Atelier).
4. Try different email provider.
5. Check corporate IT policies.

### Link not clickable

**Solutions:**
1. Ensure full URL with https://
2. Format as hyperlink.
3. Remove extra spaces.
4. Test in different email client.
5. Use URL shortener.

### Recipient can't open fFile

**Solutions:**
1. Provide clear instructions.
2. Send as SURF3D Atelier link instead.
3. Include screenshots with steps.
4. Suggest specific browser.
5. Offer video tutorial.

## Performance issues

### Slow loading

**Solutions:**
1. Optimize image sizes
2. Reduce particle counts
3. Lower quality settings
4. Check internet speed
5. Use CDN for hosting

### Laggy animations

**Solutions:**
1. Close other browser tabs.
2. Reduce animation complexity.
3. Lower particle density.
4. Update graphics drivers.
5. Try on different device.

### High CPU/memory usage

**Solutions:**
1. Close unnecessary applications.
2. Reduce canvas resolution.
3. Disable advanced effects.
4. Update browser.
5. Consider device limitations.

## Platform-specific issues

### WordPress

**Problem:** HTML file upload blocked

**Solution:**
1. Use FTP upload instead
2. Temporarily rename to .txt
3. Check security plugins.
4. Update file upload permissions.
5. Use iframe embed method.

### Shopify

**Problem:** iframe not displaying

**Solution:**
1. Check theme iframe support.
2. Use app integration.
3. Try custom liquid code.
4. Contact theme developer.
5. Test in different section.

### Wix

**Problem:** Embed not working

**Solution:**
1. Use "Embed a Site" widget.
2. Allow iframe in settings.
3. Check page permissions.
4. Try HTML embed block.
5. Verify URL accessibility.

## Browser-specific issues

### Safari

**Common Issues:**
- Stricter iframe restrictions
- WebGL compatibility

**Solutions:**
- Add `sandbox="allow-scripts"` attribute.
- Enable WebGL in Develop menu.
- Update to latest Safari version.

### Chrome

**Common Issues:**
- CORS warnings
- Mixed content blocks

**Solutions:**
- Ensure HTTPS everywhere
- Check site permissions
- Clear SSL state

### Firefox

**Common Issues:**
- Tracking protection blocks
- Enhanced privacy settings

**Solutions:**
- Whitelist SURF3D domains
- Adjust protection levels
- Check extensions

## Error messages

### "WebGL not supported"

**Meaning:** Your browser/device doesn't support 3D graphics.

**Solutions:**
1. Update browser to latest version.
2. Enable WebGL in browser settings.
3. Update graphics drivers.
4. Try different browser.
5. Use newer device if available.

### "File cannot be found"

**Meaning:** URL or file path is incorrect.

**Solutions:**
1. Double-check URL spelling.
2. Ensure file was uploaded successfully.
3. Check file permissions.
4. Verify hosting is active.
5. Test URL in new browser tab.

### "Mixed content blocked"

**Meaning:** HTTPS site loading HTTP resources

**Solutions:**
1. Change all URLs to HTTPS.
2. Update CDN links.
3. Check embed codes.
4. Verify certificate validity

## Still need help?

### Self-help resources

1. 📚 [Check documentation](../guides/embed-on-website.md)
2. 💬 [Search FAQ](../guides/faq.md)


### Contact Support

- 📧 **Email:** info@surf3d.space
- ⏱️ **Response Time:** 24-48 hours


### Before contacting support

Please include:
1. Product name
2. Browser and version
3. Operating system
4. Error message (screenshot)
5. Steps to reproduce
6. What you've already tried

### Browser console logs

To get error details:
1. Press F12 (Windows) or Cmd+Opt+I (Mac).
2. Click "Console" tab.
3. Screenshot any red errors.
4. Include in support email.

## Preventive measures

### Best practices

✅ **Always:**
- Test on multiple browsers.
- Check mobile compatibility.
- Validate HTML before deploying.
- Keep backups of customizations.
- Update to latest versions.

❌ **Avoid:**
- Very old browsers (IE11, etc.)
- Blocking javaScript
- Disabling WebGL
- Excessive customizations
- Large file attachments.

---

**Can't find your issue?** [Contact Support](contact.md) or visit [FAQ](../guides/faq.md)
