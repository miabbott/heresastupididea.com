# hereisastupididea.com

A lightweight, fully static web application that generates and displays random stupid ideas.

## Features

- **Zero dependencies**: Pure HTML, CSS, and vanilla JavaScript
- **Hybrid approach**:
  - 80 hand-crafted stupid ideas
  - 20 generative templates with word banks for endless variety
- **Lightweight**: Total size < 20KB
- **Responsive design**: Works on all devices
- **Offline capable**: Works after initial load
- **No build process**: Single HTML file

## Tech Stack

- HTML5
- CSS3 (embedded)
- Vanilla JavaScript (embedded)

## Hosting Options

This static site can be hosted on:
- GitHub Pages
- Netlify
- Cloudflare Pages
- Vercel
- Any static hosting service

All offer free tiers that are more than sufficient for this application.

## Local Testing

Simply open `index.html` in any web browser.

## File Structure

```
hereisastupididea.com/
├── index.html    # Complete application (HTML + CSS + JS)
└── README.md     # This file
```

## How It Works

The application uses a hybrid approach to generate ideas:

1. **Curated Ideas (60%)**: Hand-crafted stupid ideas selected randomly from a predefined list
2. **Template-Generated Ideas (40%)**: Mad-libs style templates that combine random words and phrases

This ensures both quality humor and endless variety.

## Customization

To add more ideas:
- Edit the `curatedIdeas` array in the embedded JavaScript
- Add new templates to the `templates` array
- Adjust the 60/40 ratio in the `generateIdea()` function

## Performance

- Load time: < 1 second
- Size: ~20KB
- No external requests
- No server-side processing required

## License

MIT License - see [LICENSE](LICENSE) file for details.
