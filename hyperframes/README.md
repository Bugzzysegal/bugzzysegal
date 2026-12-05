# BUGZZY SEGAL — HyperFrames archive film

An editable 32-second, 16:9 HTML-native motion-graphics composition built with HyperFrames.

## Included
- Eight 4-second scenes using original image files already in the site repository.
- Dark hip-hop visual language, red accent, kinetic titles, slow photo movement and transitions.
- The original Google Drive archive clip is embedded on the main artist site and archive page.
- The supplied archive clip was imported successfully for editing (MOV; vidIQ import ID: `9d360048-f092-4122-9bfc-e22fa880bc89`). The clip already contains the supplied «اللي مني مني» audio; do not add a second copy of the song over it.
- No paid rendering service has been used. The final MP4 has not yet been rendered.

## Original archive clip
- [Open original video on Google Drive](https://drive.google.com/file/d/1VqYa9V4rmnB82bE0wekI0_n-7aaTrlHH/view)
- [Open artist site](https://bugzzysegal.github.io/bugzzysegal/)
- [Open full archive](https://bugzzysegal.github.io/bugzzysegal/archive/)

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
