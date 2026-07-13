# Onboarding Fraud Blog: Vue 3 component

**Version 0.1.0** | A working starting point rather than a finished product.

A blog post series about fake sign-ups, with a detector demo.

### In this version

- Vue 3 component with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Nuxt module wrapper
- Slot for the caption
- Unit tests with Vitest

### Run

- `npm install`
- Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- `npm run dev`

```bash
npm run dev
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
