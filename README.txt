365 Days with God — installable web app
=======================================

Files in this folder:
  index.html            the app (everything is inside this one file)
  manifest.webmanifest  app name, colours and home-screen icon
  sw.js                 service worker — lets the app work with no internet
  icons/                the home-screen icons (192, 512, maskable, apple-touch)

How to install it on a phone
----------------------------
1. Put this whole folder on any https web address — GitHub Pages, Netlify,
   Cloudflare Pages or Firebase Hosting all work (they are free).
2. Open that address in Chrome on Android or Safari on iPhone.
3. Android Chrome: an "Install on this phone" button appears on the Today
   screen — tap it, or use the browser menu > Install app / Add to Home screen.
   iPhone Safari: tap Share > Add to Home Screen.
4. The icon (sun over an open book) appears on the home screen and the app
   opens full-screen, with no address bar, and works offline after the first open.

Opening index.html straight from the phone's file manager still works too —
you just get the app without the install step.
