# ReBoot hero video (HyperFrames source)

The looping background on the Home page (`assets/video/hero-loop.*`) is made from
`index.html` in this folder, a [HyperFrames](https://hyperframes.heygen.com) composition:
circuit traces carrying data pulses, with a "wipe" scan sweeping the board. It is 10 seconds
long and loops seamlessly.

## Rebuild it

Needs Node 22+ and FFmpeg.

```bash
cd video-src
npx --yes hyperframes@0.10.25 check
npx --yes hyperframes@0.10.25 render -o renders/master.mp4 --fps 30 --quality looks

# web versions (FFmpeg)
ffmpeg -y -i renders/master.mp4 -vf "scale=1600:-2:flags=lanczos,format=yuv420p" \
  -c:v libx264 -preset veryfast -crf 30 -profile:v high -movflags +faststart -an ../assets/video/hero-loop.mp4
ffmpeg -y -i renders/master.mp4 -vf "scale=1600:-2:flags=lanczos" \
  -c:v libvpx-vp9 -crf 40 -b:v 0 -cpu-used 4 -row-mt 1 -an ../assets/video/hero-loop.webm
ffmpeg -y -ss 2.5 -i renders/master.mp4 -frames:v 1 -vf "scale=1600:-2" -q:v 5 ../assets/img/hero-poster.jpg
```

The site plays the WebM first and falls back to the MP4. Visitors who have reduced motion
turned on see the still poster instead.
