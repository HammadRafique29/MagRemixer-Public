# 🎬 MagRemixer

**MagRemixer** is a Remotion-based video generation tool that creates short, engaging videos using a text/image/video-based payload. This tool is designed to help you automatically render product or informational videos, complete with voiceover, avatar animations, subtitles, transitions, and more.

🚨 **HOLD ON!** **CONTACT THE DEVELOPER BEFORE YOU RUSH!**

## 🚀 Features

- Accepts external video and image sources
- Adds animated transitions (e.g., fade)
- Supports subtitles via `.srt` files
- Uses avatars for talking-head style video narration
- Configurable frame duration and frame rate
- Portrait and landscape modes supported
- Built using [Remotion](https://www.remotion.dev/)


## Remotion Routes

```bash
#🎬 Create a Render Job
curl -X POST http://localhost:31000/renders \
  -H "Content-Type: application/json" \
  -d '{
    "durationInFrames": 300,
    "videoTitle": "EVGA GeForce RTX 3060 XC 12GB Graphics Card – P5 Series, GDDR6 Memory.",
    "videoSrc": "https://www.example.com/video/transcode/76330065be404492aaac797c7a676f54/1080x1080.mp4",
    "animation_type": "fade",
    "imageSrc": [
        "https://www.example.comtemp/a747368d-ea9e-466f-b8e1-e1bd1e0bb256.jpg"
    ],
    "totalDuration": 200,
    "video_fps": 25,
    "subtitles": "https://www.example.comtemp/audio_subtitle_76448.srt",
    "isPortrait": False,
    "video_type": "product"
}'


# 📦 Get Render Job Status
curl http://localhost:31000/renders/<jobId>


# ❌ Cancel a Specific Job (if queued or in-progress)
curl -X DELETE http://localhost:31000/renders/<jobId>


# 🧹 Delete All Rendered Videos
curl -X DELETE http://localhost:31000/renders

```


## 🛠️ Build and Run

```bash
# Git Clone Repo
git clone https://github.com/HammadRafique29/MagRemixer.git
cd MagRemixer

# Run Locally
npm install
npm run start
python3 generate_demo.py # generate sample video

# Build Docker Image
docker build -t coding_magician/magremixer .

# Run Docker Build
docker run --rm -d -p 31000:31000 \
  -e PORT=31000 \
  -e RENDER_CONCURRENCY=3 \
  -e REMOTION_SERVE_URL=http://localhost:31000/remotion \
  --name magRemixer \
  coding_magician/magremixer

# Run Docker Build [If needed to connecte docker containers]
docker run --rm -d -p 31000:31000 \
  -e PORT=31000 \
  --add-host=host.docker.internal:host-gateway \
  -e RENDER_CONCURRENCY=3 \
  -e REMOTION_SERVE_URL=http://localhost:31000/remotion \
  --name magRemixer \
  coding_magician/magremixer


# Run Unless-Stopped
docker run -d --restart unless-stopped --network host --name magremixer coding_magician/magremixer

# Open Terminal Shell
docker run  -it --rm coding_magician/magremixer /bin/bash       # (Inside Image Terminal)
docker exec -it magremixer /bin/bash  # (Inside Container Terminal)

# Commit Container:
docker commit -a "HammadRafique" -m "Updating Docker Image" magremixer coding_magician/magremixer:latest
    
```


## 📥 Dependencies
- Remotion
- React
- Node.js / Python
- Docker (optional, for containerized rendering)


## 🧑‍💻 Contributing
Contributions are welcome! If you'd like to:

- Report a bug
- Suggest a feature
- Improve documentation

Please open an issue or submit a pull request.


## 🙌 Credits
Developed by Hammad Rafique with love for clean code, performance, and productivity.

## 📬 Contact
Got questions? Reach out at
- hammadrafique029@gmail.com
- codingmagician0@gmail.com
