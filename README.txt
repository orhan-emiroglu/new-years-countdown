NEW YEARS COUNTDOWN — iPad web app

WHAT'S INCLUDED
- index.html: the complete app
- manifest.webmanifest: installable web-app settings
- sw.js: offline cache after first visit
- icon.svg: app logo/icon

RUN IT
The app is a static web app; it does not need Python, Java, a database, or a server backend.

For a quick desktop preview, open index.html in a modern browser. The countdown works, but installation/offline support requires HTTPS.

INSTALL ON IPAD
1. Put this folder on an HTTPS web host you control (for example, your own private web hosting). A PWA must be served over HTTPS for its service worker and reliable installation.
2. On the iPad, open the hosted address in Safari.
3. Tap Share, then Add to Home Screen.
4. Enable "Open as Web App" if that option appears, then tap Add.
5. Open the new Home Screen icon.

SOUND
On the iPad, open the app and tap "Enable celebration sound" once. iPadOS requires a user gesture before a web page can play audio. Keep the app open around midnight for the automatic celebration. "Preview fireworks" lets you test the visual effect and sound (if enabled).

NOTES
- Countdown uses the iPad's local date and time.
- The celebration sound is generated locally by the app; it does not download audio.
- Statistics are playful estimates, not measured personal data.
- This is a PWA package, not an Apple-signed .ipa installer. Installing a native .ipa would require an Apple developer/signing workflow.
