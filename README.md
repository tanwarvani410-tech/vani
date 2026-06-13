# vani
# StreamApp — Project Report Project Overview StreamApp is a full-stack video streaming web application developed as part of an internship assignment. The platform allows users to watch videos, comment, download content, upgrade subscription plans, and make video calls with friends. Developed by: Vani Tanwar  
cat > README.md << 'EOF'
# StreamApp 🎬

A full-stack video streaming platform built with Node.js, Express, MySQL and Socket.io.

## Features
- 🎥 Video streaming with gesture controls
- 💬 Multilingual comments with auto-moderation
- 📥 Video downloads (Free: 1/day, Premium: unlimited)
- 💳 Tiered plans - Free/Bronze/Silver/Gold via Razorpay
- 🌙 Dynamic theme based on location & time
- 📹 WebRTC video calls with screen sharing & recording
- 🔐 Region-based OTP authentication

## Tech Stack
- **Backend:** Node.js, Express.js
- **Database:** MySQL
- **Real-time:** Socket.io (WebRTC)
- **Auth:** JWT
- **Email:** Nodemailer
- **Payments:** Razorpay

## Setup
```bash
npm install
mysql -u root -p < schema.sql
cp .env.example .env
npm run dev
```

Open `http://localhost:3000`

## Developer
**Vani Tanwar** — BCA 4th Sem, GGSIPU New Delhi
EOF


