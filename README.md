# Timer site (the QR points here)

Countdown to 23 Dec 2026 (IST). At zero it shows a gift; tapping it opens the gallery site.

**Edit** `CONFIG` at the top of the `<script>` in `index.html`:
- `galleryUrl` = your gallery site's link, e.g. `https://USERNAME.github.io/GALLERY-REPO/`
- `previewKey` = same key as in the gallery

**Preview:** open `.../?peek=YOUR_KEY`. The timer is skipped, and the gift button lets you into the gallery early.

**Publish:** Settings → Pages → Branch `main`, `/ (root)` → Save.

**QR:** `pip install "qrcode[pil]"`, then `python tools/make_qr.py https://USERNAME.github.io/TIMER-REPO/`
