# 🌳 Forest Focus 3D

A study timer where every hour of focus grows a 3D tree. Finished sessions are planted in a forest you can orbit, zoom and explore.

## Features
- Stopwatch that grows your tree one stage per hour (Seed → Mature at 8 hours)
- Five detailed procedural 3D species: Oak, Pine, Cherry, Birch, Bamboo
- Every finished session is saved and planted in your forest (hover a tree to see its details)
- Auto-pause: the timer pauses when you close the page or switch tabs (the tab-switch part can be turned off)
- Data is saved in your browser (localStorage); Export/Import a JSON backup to move it between devices

## Run locally
Browsers block ES modules from `file://`, so serve the folder:

    python3 -m http.server 8000

then open http://localhost:8000

## Publish on GitHub Pages
1. Create a new public repository and upload `index.html` and `README.md`
2. Go to **Settings → Pages**
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`

## Notes
- three.js loads from the jsDelivr CDN, so an internet connection is needed. To work offline, download three.js and change the import map paths.
- Saved data belongs to one browser on one device. Clearing site data erases it, so export a backup now and then.

Built with [three.js](https://threejs.org).
