# Train Tracks: approved D1 branding

The owner selected the D1 low-poly floating-island concept. Use these supplied assets; do not regenerate or redesign them.

- `logo-source.png`: original transparent artwork.
- `logo-mark-1024.png`: transparent logo for in-game branding.
- `app-icon-1024.png`: opaque square icon; no baked corner mask.
- `play-store-icon-512.png`: opaque 512 × 512 PNG for the store listing.
- `android-res/`: ready-to-merge launcher resources (all five legacy densities, round legacy versions, adaptive v26, themed v33).
- Background: `#07172f`. Adaptive foreground is 432 × 432 with the whole artwork inside a 60%-diameter safe circle. Do not crop or add another inset.

## Android integration

Merge `android-res/` into the application's active `src/main/res/`, resolving existing resource names rather than creating duplicates. Set the application manifest's `android:icon="@mipmap/ic_launcher"` and `android:roundIcon="@mipmap/ic_launcher_round"`. Reconcile flavor overrides if present. Use the transparent logo on the home/about/loading screens with `ContentScale.Fit`. Keep existing package IDs, signing, gameplay, and ads configuration unchanged.

The API 33 monochrome layer is a white alpha silhouette for themed launchers. Test circle, squircle, and rounded-square masks, light/dark and themed launchers, Android 12 splash scaling, and mdpi/xxxhdpi previews. Use the padded foreground on the system splash; avoid doubling its inset. Build and install an APK, checking the actual launcher after reinstall/cache refresh. Real device verification has not been performed on these assets here.

## Local checkout integration

If your Android implementation is not pushed yet, fetch origin and merge this branding commit without resetting, deleting, or replacing local work. For an independently initialized local repository, bring over only `branding/` from `origin/main` after fetching, then commit it with your implementation. Do not overwrite your app with an empty remote checkout.

## Web

The matching web repository contains `public/brand/`, root favicon files and `site.webmanifest`. Its visible logos retain live text for accessibility. The manifest does not add an offline cache or service worker.
