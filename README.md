# 🎬 Memory Mix Bot

A powerful Telegram bot that creates cinematic videos from your images with smart audio integration and professional animations.

## ✨ Features

- 🎬 **8 Cinematic Animations**: fade, zoom, slide, bounce, rotate, blur, crossfade, classic
- 🎵 **Multi-Platform Audio**: YouTube, Instagram, TikTok, SoundCloud support
- 🔄 **Smart Audio Looping**: Automatically loops short audio to match video length
- 📊 **Real-time Progress Tracking**: Visual progress bars during video creation
- 👥 **Multi-User Support**: Safe for multiple users simultaneously
- 🎯 **Professional Quality**: H.264 encoding, proper aspect ratios
- 🎲 **Random Effects**: Each video gets a unique animation

## 🚀 Quick Start

1. **Add images** to your chat with the bot
2. **Send audio link** (YouTube/Instagram/TikTok) + start time
   - OR use `/default_song` for instant video creation
3. **Get your cinematic video** in seconds!

## 🎮 Commands

- `/start` - Begin creating a video
- `/default_song` - Use built-in music library (instant video)
- `/longer` - Make each image 6 seconds instead of 4
- `/change_music` - Change background music
- `/end` - Clean up files and end session
- `/help` - Show complete help

## 🛠️ Technical Details

- **Python 3.9+** with asyncio
- **MoviePy** for video processing
- **yt-dlp** for audio downloads
- **Pillow** for image processing
- **python-telegram-bot** for Telegram integration
- **Multi-user file isolation** for concurrent usage

## 📋 Requirements

See `requirements.txt` for complete dependencies.

## 🔐 Environment Variables

- `BOT_TOKEN` - Your Telegram bot token from @BotFather

## 📚 Audio Sources Supported

- YouTube (youtube.com, youtu.be)
- Instagram Reels (instagram.com)
- TikTok (tiktok.com)
- SoundCloud (soundcloud.com)

## 🎯 Perfect For

- Social media content creation
- Memory videos with music
- Quick video slideshows
- Automated video generation
- Family photo albums with music

---

**Built with ❤️ for creating amazing memories!**
