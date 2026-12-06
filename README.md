# iFruit Mobile (Android prototype)

This is a small Android app wrapping a self-contained HTML/CSS/JavaScript phone prototype in a WebView.

## Build automatically on GitHub

1. Create a new GitHub repository. Public is easiest for a free build workflow.
2. Upload the **contents** of this folder to the repository root (not the outer ZIP file).
3. Open the repository's **Actions** tab and select **Build Android APK**.
4. Wait for the run to finish. Under **Artifacts**, download `iFruitMobile-debug-apk`.
5. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.

The workflow builds a debug APK for testing. It is not a Play Store release-signed APK.

## Prototype features

- Character picker: Michael, Trevor, Franklin
- Simulated phone power-on and lock screen
- Different frame accents per character
- Trevor cracked-glass overlay (decorative; touch still works)
- Home-screen app tiles and simple placeholder app screens

The current art is an original fan-made approximation, not extracted GTA V artwork/audio. Add only media you have permission to use.
