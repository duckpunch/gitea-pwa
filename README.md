# Gitea PWA Support

Add Progressive Web App (PWA) support to your Gitea instance, enabling "Add to Home Screen" functionality on iOS and Android devices.

## Features

- Works with iOS Safari "Add to Home Screen"
- Works with Android Chrome "Install App"
- Uses Gitea's existing logo assets
- Upgrade-safe (doesn't modify Gitea core files)
- Easy to customize

## Installation

1. Locate your Gitea custom directory. Common locations:
   - Docker: `/data/gitea/` (mount point)
   - Binary: `$GITEA_CUSTOM` or `./custom/` relative to Gitea binary
   - Package installs: `/var/lib/gitea/custom/`

2. Copy the `custom/` directory contents to your Gitea custom directory:

   ```bash
   # Example for Docker
   cp -r custom/* /path/to/gitea/data/

   # Example for binary install
   cp -r custom/* /path/to/gitea/custom/
   ```

3. Restart Gitea:

   ```bash
   # Docker Compose
   docker compose restart gitea

   # Systemd
   sudo systemctl restart gitea
   ```

4. Verify installation by visiting `https://your-gitea-instance/manifest.json`

## Customization

### Change App Name

Edit both files:

1. `custom/public/manifest.json`:
   ```json
   {
     "name": "Your Git Server",
     "short_name": "Git",
     ...
   }
   ```

2. `custom/templates/custom/header.tmpl`:
   ```html
   <meta name="apple-mobile-web-app-title" content="Your Git Server">
   ```

### Change Theme Color

The default green (`#609926`) matches Gitea's branding. To change it:

1. `custom/public/manifest.json`:
   ```json
   {
     "theme_color": "#your-color",
     "background_color": "#your-bg-color",
     ...
   }
   ```

2. `custom/templates/custom/header.tmpl`:
   ```html
   <meta name="theme-color" content="#your-color">
   ```

### Custom Icons

For the best experience on iOS, provide a 180x180 PNG icon:

1. Create `custom/public/apple-touch-icon.png` (180x180 pixels)

2. Uncomment the custom icon line in `custom/templates/custom/header.tmpl`:
   ```html
   <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
   ```

For Android, you can add multiple icon sizes to `manifest.json`:

```json
"icons": [
  {
    "src": "/icons/icon-192.png",
    "sizes": "192x192",
    "type": "image/png"
  },
  {
    "src": "/icons/icon-512.png",
    "sizes": "512x512",
    "type": "image/png"
  }
]
```

### iOS Status Bar Styles

The `apple-mobile-web-app-status-bar-style` can be:

- `default` - Black text, white background
- `black` - White text, black background
- `black-translucent` - White text, transparent (content extends under status bar)

## Directory Structure

```
custom/
├── public/
│   └── manifest.json          # PWA manifest file
└── templates/
    └── custom/
        └── header.tmpl        # Injected into <head> of every page
```

## How It Works

Gitea supports customization through a `custom/` directory:

- Files in `custom/public/` are served at the web root
- Templates in `custom/templates/custom/` override defaults
- `header.tmpl` content is injected into the `<head>` of every page

This approach is upgrade-safe because it doesn't modify any Gitea core files.

## Testing

### iOS
1. Open your Gitea instance in Safari
2. Tap the Share button
3. Select "Add to Home Screen"
4. The app should appear with the Gitea logo

### Android
1. Open your Gitea instance in Chrome
2. Tap the three-dot menu
3. Select "Install app" or "Add to Home screen"

### Desktop Chrome
1. Visit your Gitea instance
2. Look for the install icon in the address bar
3. Or use Menu > "Install Gitea..."

## Troubleshooting

**Manifest not loading:**
- Check that `/manifest.json` is accessible (no 404)
- Verify file permissions
- Clear browser cache

**Icons not showing on iOS:**
- iOS requires PNG format (not SVG)
- Icon should be exactly 180x180 for apple-touch-icon
- Clear Safari cache and re-add to home screen

**Changes not appearing:**
- Restart Gitea after making changes
- Clear browser cache
- On iOS, remove and re-add home screen icon

## License

This customization is provided under the MIT License. Use freely with any Gitea installation.
