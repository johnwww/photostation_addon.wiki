# Old workflow
Previously my personal workflow was like this:

1. Make photos on a camera & 2 phones

1. Every once in a while go to the study, start iMac, launch Aperture, connect camera, download pictures

1. Aperture also downloads phone pictures uploaded to OneDrive

1. Scan through all downloaded photos and rate them 1-5 stars

1. Upload best rated photos to private Flickr album

1. Enjoy photos in the living room on an iPad using Flickr app

While I have been a happy Aperture user for >10 years, it was clear that Aperture was not future-proof:

1. Aperture no longer supported/improved

1. Restricted to using master iMac with Aperture for rating; can not use PC/iPad/laptop/phone for rating photos

1. Phone pictures uploaded to cloud only visible after processing via Aperture

# New workflow
Current workflow now is:

1. Make photos on a camera & 2 phones

1. NAS copies continuously new photos from OneDrive

1. Every once in a while put SD card in USB reader, plug in NAS & copy new photos

1. Rating of photos via PhotoStation addon on any device

1. Assign best rated to PhotoStation album

1. Enjoy photos in the living room on an iPad using PhotoStation album app

This workflow solves all the previous issues:

- No longer depends on Aperture

- Any device can be used for rating photos

- Phone pictures in the cloud are copied to the NAS & indexed continuously and available in PhotoStation near-realtime

# Alternatives considered
Various alternatives have been considered before settling on my current workflow, including:

Use cloud based solution (iCloud, OneDrive, Flickr, Google Photos & Box evaluated), however:
- I have 2TB of photos & videos so this is quite expensive
- Uploading is slow. Despite my broadband upload speeds to cloud are quite low, so uploading a few GB after a shoot takes quite long
- Almost all cloud based solutions have only a very simple rating mechanism (single star/heart/favorites), while I strongly prefer a 1-5 scale

Use file based solution (store files centrally, use simple photo editor to edit EXIF meta-data), however:
- Hardly any iPad apps exist that can work with EXIF data (esp editing)
- Working with database of >100.000 (big) photos on a NAS is slow due to lack of caching & thumbnails
- Various EXIF tags used for rating by different apps; not all apps/viewers compatible