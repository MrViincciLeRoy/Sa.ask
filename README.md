# Sa.ask Project
## Overview
The Sa.ask project is a Python-based application that generates and uploads videos to YouTube based on Reddit posts. It utilizes various APIs and libraries to fetch Reddit data, generate videos, and upload them to YouTube.
## Key Features
- Fetches Reddit posts from various subreddits
- Generates videos based on the fetched posts
- Uploads the generated videos to YouTube
- Supports various video formats and resolutions
## Tech Stack
- Python 3.x
- Google API Client Library for YouTube
- Reddit API
- Kokoro library for text-to-speech
- Pillow library for image processing
## Installation
1. Clone the repository: `git clone https://github.com/username/Sa.ask.git`
2. Install the required libraries: `pip install -r requirements.txt`
3. Set up the environment variables: `GDRIVE_SERVICE_ACCOUNT`, `GDRIVE_MINECRAFT_ID`, `GDRIVE_SUBWAY_ID`, etc.
## Usage
1. Run the `download_from_drive.py` script to download the required backgrounds
2. Run the `make_video.py` script to generate the videos
3. Run the `upload_to_youtube.py` script to upload the generated videos to YouTube
## Environment Variables
- `GDRIVE_SERVICE_ACCOUNT`: The path to the Google Drive service account credentials file
- `GDRIVE_MINECRAFT_ID`: The ID of the Minecraft background video on Google Drive
- `GDRIVE_SUBWAY_ID`: The ID of the Subway background video on Google Drive
- `TOKEN_PATH`: The path to the YouTube API token file
- `METADATA_PATH`: The path to the metadata file for the generated videos

```