CALL//SIM — PWA Incoming Call Simulator

CONTENTS
- index.html             App interface and all functionality
- manifest.webmanifest   PWA install metadata
- sw.js                  Offline cache service worker
- icon.svg               App icon

LOCAL PREVIEW
Opening index.html directly lets you preview the simulator, but PWA installation and
offline caching require a secure HTTPS origin (or localhost).

FREE PUBLISHING WITH GITHUB PAGES
1. Create a PUBLIC GitHub repository, for example: callsim.
2. Upload all four files (index.html, manifest.webmanifest, sw.js, icon.svg)
   into the repository root. Keep the filenames unchanged.
3. Commit the files to the main branch.
4. Open Settings > Pages.
5. Under Build and deployment, select "Deploy from a branch".
6. Select branch "main" and folder "/ (root)", then Save.
7. Wait for GitHub Pages to publish. Your URL will look like:
   https://YOUR-USERNAME.github.io/callsim/

INSTALL
- Android Chrome: open the HTTPS site, tap the browser menu (⋮), then
  "Install app" or "Add to Home screen".
- iPhone Safari: open the HTTPS site, tap Share, then "Add to Home Screen".
- Desktop Chrome/Edge: use the install icon in the address bar or browser menu.
Install prompts vary by browser. The app can also be used as a normal website.

IMPORTANT
This is a fictional visual simulation only. It does not place or receive phone calls,
spoof caller ID, access contacts, use the microphone/camera, or collect personal data.
The answer/reject actions only change the on-screen demo state.
