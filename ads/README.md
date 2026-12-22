# ShowMasr ad media

Served to the customer app, the admin app and showmasr.com from raw.githubusercontent.com.

    ads/big/     the original upload, exactly as the admin app stored it (print/source quality)
    ads/light/   the mobile version: images 1080x608 WebP, video 1080p H.264 (no audio)

The light version is what the app and the site load. It is produced automatically from `ads/big/`
by `.github/workflows/ads.yml` (see the workflow for the exact conversion), so a new ad uploaded in
the admin app needs no manual step: it lands in Supabase storage, the row appears in the `ads` table,
and the workflow copies it here in both forms within a few minutes.

Rule: a light file keeps the source file's basename with a `.webp` (image) or `.mp4` (video) suffix.
`ad-1-packaging-app.png` -> `ads/light/ad-1-packaging-app.webp`.
