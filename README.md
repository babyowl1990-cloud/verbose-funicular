# verbose-funicular
image_forensics_lab.html in one line: a self-contained, offline-capable browser app for eyeballing whether a photo's been faked, and for auditing/scrubbing what a batch of photos leaks about you.

Broken down, it's really two tools sharing one shell:

Single-Image Forensics — drop in one photo and it runs the classic manual-inspection toolkit on it: Error Level Analysis, Sobel edge detection, luminance isolation, a noise-fingerprint pass, an RGB histogram, and a heuristic depth map you can spin into a 3D point cloud or textured mesh (with WASD fly-through) and export as GLB/PLY. Real EXIF gets pulled and scored into a rough "Likely Authentic / Possibly Modified / Highly Suspicious" verdict — nothing fabricated, it just flags what's actually present or missing (no camera info, a software edit tag, etc.).

Batch EXIF Search — drop in a folder's worth of photos and search/filter/sort them by camera, GPS, edit history, or duplicates, see them plotted on a map by where they were taken, and strip metadata (individually or in bulk as a zip) before you share them anywhere.

Underneath, it's plain HTML/CSS/JS with Three.js, Leaflet, and a vendored EXIF.js — no build step, no backend, everything runs client-side. 

Mostly... i just built this for forensics because i like learning about this. (my favorite test project)
