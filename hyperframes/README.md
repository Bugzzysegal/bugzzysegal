# BUGZZY SEGAL — HyperFrames archive film

An editable 32-second, 16:9 HTML-native motion-graphics composition built with HyperFrames.

## Included
- Eight 4-second scenes using original image files already in the site repository.
- Dark hip-hop visual language, red accent, kinetic titles, slow photo movement and transitions.
- No generated footage, no paid rendering service, and no audio track added yet.

## Render locally
Requirements: Node.js 22.19+ and FFmpeg.

```bash
npx hyperframes init bugzzy-archive-film
```

Copy this folder's `index.html` into the created project's composition entry (keep the image paths valid, or copy the referenced original images into the project root and adjust paths), then:

```bash
npx hyperframes preview
npx hyperframes render
```

The final MP4 is produced by the local HyperFrames CLI. This repository commit contains the editable composition source, not a rendered MP4.
