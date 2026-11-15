# OSINT for Beginners

**Version 0.1.0** | Small and still changing.

Course notes for tracing where a photo came from, using public tools and clear ethics.

### In this version

- WordPress plugin with the ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Gutenberg block
- Per-page referral code override
- uninstall.php to clean up the option

### Run

- Copy the folder into `wp-content/plugins/` and activate it.
- Settings, then FaceSeek widgets: enter your referral code.
- Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

### Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

This repo works fully offline. For a hosted face-search API, see https://www.faceseek.online/resources#api.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
