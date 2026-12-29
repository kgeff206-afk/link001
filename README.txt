WEBSITE INSTALL-LINK CREATOR

DEPLOY
1. Extract this ZIP.
2. Create a NEW project in your own Vercel account and upload/import this folder.
3. Choose Framework Preset: Other. No build command is needed.
4. Deploy. Open the HTTPS domain Vercel gives you.
5. Enter the destination website URL and name, create the link, and share it.

HOW USERS INSTALL
Android: Open the generated link, tap Open the actual website, then in Chrome use the three-dot menu > Install app (if offered) or Add to Home screen.
iPhone/iPad: Open the generated link, tap Open the actual website, preferably in Safari, then Share > Add to Home Screen > Add.

WHY THIS MAKES THE ICON OPEN THE RIGHT WEBSITE
The user adds the shortcut while on the destination website itself. The saved home-screen shortcut therefore points to the destination domain, not this guide.

IMPORTANT LIMITATIONS
- You do not need access to the destination website's Vercel account to host this guide.
- Without control of the destination domain, this guide cannot add a manifest/service worker to it, force a true PWA installation, customize its home-screen icon/name reliably, or make it work offline.
- On Android, "Install app" is available only if the destination website already meets browser PWA requirements. Otherwise "Add to Home screen" creates a shortcut.
- On iPhone, use Safari > Share > Add to Home Screen. Chrome on iPhone does not provide Android-style PWA installation.
- This is not an APK or native app. It is a direct home-screen website shortcut. The destination normally needs internet.
- The guide itself has basic offline caching; this does not cache the destination website.
