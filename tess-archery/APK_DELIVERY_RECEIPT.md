# Everdeen APK delivery receipt

Built: 2026-11-28 01:06 EET
Source: G3need/G3need.github.io CI run 46080190275 (build-apk, success)
Artifact: quiver-apk -> C:\Users\Geneed\Desktop\quiver-stable-signed.apk
Size: 3242909 bytes
SHA-256: e8e5d5cdd4e77a32c47c31bfe7b46f2f8bd2b0d868d7d8b5b942c3bb91b63a1f

## Verified
- Signer: CN=Everdeen, O=Fleet, digest 20a3b582f1e46a319b6ca6b3674018eac23d85044aeff1498883b620670f6f0e
  (same stable key on every CI build, so an update installs in place and keeps WebView localStorage alarms)
- apksigner verify: rc=0
- In-app images: 5 inlined data URIs, 2 icon data URIs, 0 raw `src="assets/..."` refs
  (the two stale Desktop APKs had 5 raw refs and 0 inline -> broken inside-app icons)
- Launcher icons: all five densities mdpi/hdpi/xhdpi/xxhdpi/xxxhdpi present

## Root causes fixed
1. Broken in-app icons: stale APKs were rebuilt outside CI so inline_assets.py never ran;
   WebView refused the file:// subresources and showed empty images. CI build inlines them.
2. Alarms reset: stale APKs were signed with two different throwaway keys (QUIVER debug / Android Debug),
   so Android treated each install as a new app and wiped data. Stable CI key fixes in-place updates.
