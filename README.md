⚡ LivePlus

A browser extension for Chromium-based browsers (Chrome, Edge, Brave, Opera) that enhances the livestream viewing experience on Twitch, YouTube, and Kick, with built-in support for Portuguese, English, and Spanish.

✨ Features

Floating Live & Focus:

Support for floating video windows (Picture-in-Picture).

Clean UI to hide top and side navigation bars.

Cinema Mode to dim surrounding elements and keep the focus on the stream.

Real-Time Video Filters:

Independent adjustments for Brightness, Contrast, Saturation, and Sharpness directly on the video player.

Custom Chat:

Live controls for Font Size, Letter Spacing, and Font Family without disrupting chat scrolling.

Volume & Audio Booster:

Audio amplification from 0% up to 300% with a built-in dynamics compressor and quick presets (Mute, Normal, Boost).

MultiLive:

Translucent grid to watch multiple livestreams simultaneously from Twitch, YouTube, and Kick in a single tab.

Favorites & Live Alerts:

Periodic monitoring of your favorite channels with on-screen toast notifications and an optional sound alert when they go live.

Locally Saved Profiles:

Settings are automatically saved per platform and channel directly in your browser.

🚀 How to Install (Developer Mode)

Go to the Releases tab of this repository and download the .zip file for the latest version (or click Code > Download ZIP).

Extract the contents of the .zip file into a folder on your computer.

Open your browser and go to chrome://extensions (or edge://extensions in Microsoft Edge).

Enable Developer mode in the top-right corner.

Click Load unpacked and select the folder containing manifest.json.

Open a stream on Twitch, YouTube, or Kick and click the ⚡ LivePlus button in the bottom-left corner.

🛠️ Project Structure

manifest.json — Manifest V3 configuration, permissions, and script injection across supported platforms.

db.js — Local persistence layer for preferences per channel and platform.

content.js — Control panel UI, filters, audio booster, MultiLive, live alerts, and internationalization.

styles.css — Styling for the panel, MultiLive grid, cinema mode, and chat typography.

PRIVACY.md — Extension privacy policy.

🔒 Privacy

LivePlus does not collect, sell, or send personal data to external servers. All preferences and channel lists are stored locally in your browser. See PRIVACY.md for more details.
