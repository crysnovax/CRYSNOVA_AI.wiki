```markdown
# ✦ CRYSN⚉VA AI — Premium WhatsApp Bot Wiki

Welcome to the **CRYSNOVA AI** documentation — the most advanced, modular, and beginner‑friendly WhatsApp bot built with Node.js and [@whiskeysockets/baileys](https://github.com/WhiskeySockets/Baileys).  
Whether you're a beginner or a power user, this bot delivers **enterprise‑grade features** with zero complexity.

> 💡 Follow the [YouTube series](https://youtube.com/@crysnovax) to build it step by step — 1–2 new commands per episode!

---

## 🧭 Quick Navigation

| Section | Description |
|---------|-------------|
| [🚀 Getting Started](Getting-Started) | Installation, first run & configuration |
| [📜 Command List](Commands) | All 250+ commands with examples |
| [⚙️ Adding New Commands](Adding-Commands) | Dynamic plugin system explained |
| [🛠️ Troubleshooting](Troubleshooting) | Common errors & fixes |
| [☁️ Hosting Guide](Hosting) | Deploy on free/cheap panels (24/7) |
| [🔄 Update & Self-Update](Self-Update) | Keep your bot current automatically |
| [🤝 Contributing](Contributing) | Add features or fix bugs |
| [📝 Changelog](Changelog) | Version history & upcoming features |

---

## 🚀 Getting Started

### Requirements
- **Node.js** v18 or higher
- **npm** or **yarn**
- A **WhatsApp** account (free)

### Quick Install

```
bash
git clone https://github.com/crysnovax/CRYSNOVA_AI
cd CRYSNOVA_AI
npm install
npm start
```

Scan the QR code with WhatsApp → Settings → Linked Devices → Link a Device.

✅ First run automatically creates .env – you only need to enter your owner number and bot name once.

---

📜 Command List

Prefix: . (dot) — changeable in config.env

🤖 AI & Generation (Premium Feel)

Command Description
.gpt <prompt> ChatGPT-4 powered assistant
.deepseek <prompt> DeepSeek AI (advanced reasoning)
.gemini <prompt> Google Gemini integration
.imagine <prompt> Generate image from text (AI)
.upscale (reply to image) 4x upscale without quality loss
.rmbg (reply to image) Remove background (AI)
.cartoon (reply to image) Turn photo into anime/cartoon style
.story <topic> Generate creative short story
.code <query> Generate code snippets (any language)
.horror <prompt> AI horror story generator

🖼️ Media Editing

Command Description
.imgwm "text" [position] Add text watermark to image
.watermark (reply to video) Add watermark to video
.glow, .sparkle, .xblur Artistic image filters
.brightness, .contrast Adjust image lighting
.invert, .pixel Special effects
.toimg (reply to sticker) Convert sticker back to image
.togif (reply to video/sticker) Convert to GIF

📥 Downloaders (Unlimited)

Command Description
.yt <url> YouTube video/audio (up to 4K)
.tiktok <url> TikTok video without watermark
.instagram <url> Instagram photo/reel/story
.facebook <url> Facebook video downloader
.spotify <url> Spotify track to MP3
.pinterest <query> Bulk image download
.mediafire <url> Direct MediaFire download
.apk <app name> APK downloader

🎵 Audio Effects

Command Description
.8d, .bass, .nightcore Audio enhancers
.reverse, .slow, .fast Speed/tempo effects
.echo, .robot, .chipmunk Fun voice mods
.merge (reply to 2+ audios) Merge audio tracks
.toaudio (reply to video) Extract audio as MP3

👥 Group Management

Command Description
.tagall Mention all members
.hidetag Send hidden mention
.antilink <on/off> Block group links
.antiword <word> Auto-delete forbidden words
.warn <@user> Warn a member
.kick <@user> Remove member
.promote, .demote Admin management
.setwelcome <message> Custom welcome message
.mute, .unmute Mute group temporarily

🌐 Utility & Productivity

Command Description
.qr <text/url> Generate QR code
.qrread (reply to image) Decode QR code
.short <url> Shorten link (custom domain)
.tr <text> [lang] Translate 250+ languages
.remind <time> <message> Set reminder
.tempemail Generate disposable email
.sms24 Temporary SMS number
.weather <city> Live weather forecast
.crypto <symbol> Real‑time crypto prices

🎨 Fonts & Styles

Command Description
.font <text> 100+ stylish fonts (glitch, gothic, cursive, etc.)
.xfont <text> Exotic Unicode fonts
.botfont Change bot's display font
.delfonts Reset to default

⚙️ Owner Only

Command Description
.update Pull latest GitHub + npm install
.restart Restart bot remotely
.mode Toggle public/private mode
.setvar <key> <value> Set environment variable
.getvar <key> View variable
.eval <code> Execute JavaScript (advanced)
.stats Bot performance & usage stats
.sudo <add/remove> <number> Manage sudo users

---

⚙️ Adding New Commands (Plugin System)

CRYSNOVA AI uses a dynamic plugin system – just drop a .js file into plugins/ and the bot loads it instantly. No restarts, no complex configuration.

Command Template

```
javascript
module.exports = {
    name: 'mycommand',
    alias: ['mc', 'mycmd'],
    desc: 'What this command does',
    category: 'Utility',
    reactions: { start: '🔄', success: '✅' },

    execute: async (sock, m, { prefix, args, reply }) => {
        // Your logic here
        reply('Hello, world!');
    }
};
```

Auto‑Reload

· Add/remove commands anytime – bot auto‑detects changes.
· Errors never crash the bot – logged gracefully.

---

🛠️ Troubleshooting

Problem Solution
QR code not showing Restart bot, check console logs. Use pairing code fallback.
Bot disconnects frequently Use a stable host (Railway/Render). Add keep‑alive ping.
"Invalid session" error Delete auth_info_baileys/ and re‑pair.
Command not found Check prefix in .env. Verify file is in correct category folder.
Media download fails File too large? WhatsApp limit is 100MB.

For more help, join the Support Group or open a GitHub issue.

---

☁️ Hosting Guide (24/7 Free Options)

Recommended Platforms

Platform Free Tier Uptime Ease
Railway $5 credit/month 24/7 ⭐⭐⭐⭐⭐
Render 750 hours/month Sleeps after inactivity ⭐⭐⭐⭐
Koyeb Free forever 24/7 (with ping) ⭐⭐⭐⭐
bot-hosting.net Free 24/7 ⭐⭐⭐

One‑Click Deploy Buttons

https://railway.app/button.svg
https://render.com/images/deploy-to-render-button.svg
https://www.koyeb.com/static/images/deploy/button.svg

💡 Pro Tip: Use a free cron job (e.g., cron-job.org) to ping your bot every 10 minutes – prevents sleeping on Render/Koyeb.

---

🔄 Update & Self-Update

Manual Update

```
bash
git pull
npm install
npm restart
```

Remote Update (Owner only)

Send .update in WhatsApp – bot pulls latest code, installs dependencies, and restarts automatically.

Auto‑Update on Boot

Set AUTO_UPDATE=true in .env – bot checks for updates every time it starts.

---

🤝 Contributing

We welcome contributions! Here's how:

1. Fork the repository.
2. Create a feature branch (git checkout -b feature/amazing-cmd).
3. Add your command in plugins/Category/yourcmd.js (follow the template).
4. Test thoroughly.
5. Commit and push.
6. Open a Pull Request against main.

Please follow the existing code style and update the Commands wiki page if adding a new command.

---

📝 Changelog

v2.8.8.1 (Current)

· ✨ Added AI image generation (.imagine)
· ✨ Added video watermarking (.watermark)
· 🐛 Fixed pairing code issues
· 📚 Updated wiki with 250+ commands

v2.8.0

· 🔥 Complete rewrite with dynamic plugin system
· 🌐 Multilingual support (250+ languages)
· 🎨 100+ fonts & styling
· 📱 Button menus & slide UI
· 🛡️ Anti‑ban & stable connection improvements

Upcoming (v3.0)

· 🤖 Custom AI agent training
· 💎 Premium tier system (crypto payments)
· 🎥 Live streaming tools
· 📊 Advanced analytics dashboard

---

💬 Community & Support

· YouTube Tutorials: @crysnovax
· WhatsApp Channel: Join for updates
· Support Group: Get help
· Telegram: @crysnovax
· GitHub Issues: Report bugs

---

<div align="center">

© 2026 CRYSNOVA AI. Built with 💙 by crysn⚉va.

The most advanced WhatsApp bot – now in your hands.

⭐ Star this repo if you love it! ⭐

</div>
```