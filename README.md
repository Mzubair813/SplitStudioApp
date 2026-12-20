# Split Studio (Android — Kotlin)

Play Store-safe 9:16 split-screen reaction video creator app using **CameraX**, **Media3 ExoPlayer**, and **Media3 Transformer**.

## Kya Shamil Hai
- **Top Slot:** Live Front Camera (CameraX) with Mirror + Zoom controls + 3-2-1 countdown recording.
- **Middle Text Strip:** Editable Urdu/Hindi/English caption banner, font size slider, color presets.
- **Bottom Slot:** Gallery video import (`PickVisualMedia`), ExoPlayer playback, zoom, custom border thickness/radius/color.
- **Export 9:16 MP4:** One-click `1080×1920` H.264/AAC MP4 export saved directly to `Movies/SplitStudio`.
- **Play Store Safe:** Direct YouTube/FB/TikTok downloaders intentionally excluded so the app passes Google Play policy checks.

## Android Studio Mein Kaise Chalayein
1. Is folder ko unzip karein aur **Android Studio** mein open karein.
2. **Sync Project with Gradle Files** par click karein (internet ON rakhein taake CameraX & Media3 libraries download ho jayein).
3. Apna Android phone USB debugging ON karke connect karein aur **Run (▶)** dabayein.
4. Play Store launch ke liye: **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)**.
