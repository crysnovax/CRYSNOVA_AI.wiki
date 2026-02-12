# Hosting Guide

## Recommended Free/Cheap Options
- Spaceify / anel.spaceceify.eu (what you're using)
- Koyeb, Render, Railway (free tier)
- Replit (easy for beginners)
- VPS (DigitalOcean, Vultr) for full control

## Panel Setup Tips
- Select Node.js v18+ or latest LTS
- Install dependencies: `npm install`
- Run: `node index.js`
- Use PM2 if available: `pm2 start index.js --name crysnova`

## Auto-Restart
Most panels restart on crash/exit — use `.restart` command if implemented.
Node.js
npm install
node index.js