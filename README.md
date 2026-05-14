<div align="center">

<img src="https://img.shields.io/badge/Ideathon_2026-NIT_Durgapur-1a4a2e?style=for-the-badge&labelColor=0f2d1a" />
&nbsp;
<img src="https://img.shields.io/badge/Status-MVP_In_Progress-f5c842?style=for-the-badge&labelColor=0f2d1a" />
&nbsp;
<img src="https://img.shields.io/badge/Team-Wasuli-40916c?style=for-the-badge&labelColor=0f2d1a" />

<br /><br />

```
██╗  ██╗██████╗ ██╗███████╗██╗  ██╗██╗    ███████╗███████╗████████╗██╗   ██╗
██║ ██╔╝██╔══██╗██║██╔════╝██║  ██║██║    ██╔════╝██╔════╝╚══██╔══╝██║   ██║
█████╔╝ ██████╔╝██║███████╗███████║██║    ███████╗█████╗     ██║   ██║   ██║
██╔═██╗ ██╔══██╗██║╚════██║██╔══██║██║    ╚════██║██╔══╝     ██║   ██║   ██║
██║  ██╗██║  ██║██║███████║██║  ██║██║    ███████║███████╗   ██║   ╚██████╔╝
╚═╝  ╚═╝╚═╝  ╚═╝╚═╝╚══════╝╚═╝  ╚═╝╚═╝    ╚══════╝╚══════╝   ╚═╝    ╚═════╝
```

### 🌾 Direct Farmer-to-Consumer Digital Marketplace

*"Bridging Farmers and Consumers for a Transparent and Sustainable Future"*

<br />

[![React](https://img.shields.io/badge/React.js-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://mongodb.com)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Razorpay](https://img.shields.io/badge/Razorpay-02042B?style=flat-square&logo=razorpay&logoColor=3395FF)](https://razorpay.com)
[![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=flat-square&logo=googlemaps&logoColor=white)](https://developers.google.com/maps)

<br />

### 🚧 Live Prototype (Work in Progress)

> ⚠️ **This is an early-stage UI prototype — not the full working product.**
> Core flows and screens are live for demonstration. Backend integration, payments, and real-time features are actively being built.

**👉 [View Live Prototype → krishi-setu-six.vercel.app](https://krishi-setu-six.vercel.app/)**

*I'm actively working on building out the complete platform. Stay tuned for updates!*

</div>

---

## 🚨 The Problem We're Solving

India's agricultural supply chain is deeply broken. A tomato that leaves a farmer's hand at **₹10** reaches the consumer's table at **₹55+** — a **5.5× inflation** fuelled entirely by intermediaries who add cost but no value.

```
🧑‍🌾 Farmer      🤝 Middleman    🏭 Wholesaler   🏪 Retailer     👤 Consumer
   ₹10      →      ₹18       →      ₹28       →      ₹40       →     ₹55+
            +80%            +56%             +43%             +38%
```

| The Damage | Scale |
|---|---|
| 🔴 Farmer profits lost to middlemen | **25 – 40%** |
| 🟠 Price paid by consumer vs. farm price | **2× – 3× higher** |
| 🔴 Agricultural produce wasted annually | **30%** |
| ⚫ Market transparency for marginal farmers | **Zero** |

---

## 💡 Our Solution — KrishiSetu

**KrishiSetu** (कृषि सेतु — *Agriculture Bridge*) is a Smart Farm-to-Home Marketplace that **eliminates every middleman** with direct digital connections between farmers and consumers.

> No agents. No markups. No opacity. Just food — from the field to your door.

---

## ✨ Core Features

| Feature | Description |
|---|---|
| 📦 **Direct Produce Listing** | Farmers photograph & list produce in minutes with AI-suggested pricing |
| 📍 **Location Discovery** | GPS-powered map to find the nearest farms and freshest stock |
| 💳 **Digital Payments** | Seamless UPI, card & wallet payments via Razorpay with instant farmer settlement |
| 🚚 **Real-time Order Tracking** | Live GPS tracking from field pick-up to doorstep delivery |
| 🌐 **Multi-language Support** | Fully localized in **12 Indian languages** — truly rural-first |
| 🧺 **Subscription Baskets** | Weekly/monthly fresh produce bundles — predictable income for farmers |
| 🤖 **AI Smart Matching** | Matches orders to the optimal nearby farm by proximity, freshness & rating |
| 📊 **Farmer Analytics Dashboard** | Earnings, order volume, ratings & trend visualization per farmer |

---

## 📊 Market Opportunity & Impact

<table>
<tr>
<td align="center"><b>146M</b><br/><sub>Indian Farmers</sub></td>
<td align="center"><b>$24B</b><br/><sub>Digital Agri Market</sub></td>
<td align="center"><b>70%</b><br/><sub>Prefer Fresh Farm Products</sub></td>
<td align="center"><b>67%</b><br/><sub>Rural Smartphone Penetration</sub></td>
</tr>
</table>

**Expected outcomes at scale:**
- 🌱 **+50%** farmer income boost through direct sales
- 💸 **−25%** consumer cost for fresh produce
- ♻️ **−30%** food wastage via demand prediction
- 🔍 **100%** price transparency — every rupee traceable

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        KrishiSetu Platform                       │
├──────────────────┬──────────────────────┬───────────────────────┤
│   Farmer App     │   Consumer App       │   Admin Dashboard     │
│   (React.js)     │   (React.js)         │   (React.js)          │
├──────────────────┴──────────────────────┴───────────────────────┤
│                        Node.js API Layer                         │
├───────────────┬──────────────┬──────────────┬───────────────────┤
│   MongoDB     │   Firebase   │  Google Maps │   Razorpay        │
│ (Product DB)  │ (Realtime)   │  (Location)  │  (Payments)       │
├───────────────┴──────────────┴──────────────┴───────────────────┤
│              AI/ML Engine — Pricing & Smart Matching             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔄 How It Works — 6-Step Flow

```
01 ──────── 02 ──────── 03 ──────── 04 ──────── 05 ──────── 06
🧑‍🌾            📤            🛒            🤖            🚀            ⭐
Farmer       Product      Customer     Smart        Delivery     Rating &
Register     Upload       Orders       Matching     Logistics    Feedback

Mobile App   MongoDB     Razorpay    AI Engine    GPS Track    Firebase
+ Web        Cloud DB    GPS Track   Recommend    Cold Chain   Realtime
```

---

## 🗺️ Development Roadmap

```
✅  DONE      Farmer Research & Field Interviews
✅  DONE      User Surveys Conducted (500+ responses)
✅  DONE      UI/UX Prototype Designed (Figma)
✅  DONE      Backend Architecture Ready
✅  DONE      Frontend Prototype Live → krishi-setu-six.vercel.app
🔄  ACTIVE    MVP Development (Backend + API Integration)
🔄  ACTIVE    Payment Gateway & Real-time Features
📅  PLANNED   Local Pilot Testing — Q3 2026
🚀  FUTURE    Nationwide Launch — Q1 2027
```

---

## 🔭 Future Scope

| Module | Description |
|---|---|
| 🤖 **AI Crop Demand Prediction** | ML forecasting to help farmers plan harvest volumes proactively |
| ⛓️ **Blockchain Transparency** | Immutable farm-to-fork traceability ledger for every order |
| 🌿 **IoT Smart Farming** | Soil sensors + weather data for precision farming recommendations |
| ❄️ **Cold Storage Network** | Shared cold facilities to extend shelf life and reduce spoilage |
| 🚁 **Drone Field Monitoring** | AI-powered crop health monitoring via aerial imaging |
| 🇮🇳 **Nationwide Logistics** | Pan-India delivery connecting remote districts to urban consumers |

---

## 🛠️ Tech Stack

```
Frontend     React.js · Tailwind CSS · Framer Motion
Backend      Node.js · Express.js · REST APIs
Database     MongoDB (products, users) · Firebase (real-time sync)
Payments     Razorpay (UPI, cards, wallets)
Maps         Google Maps Platform · GPS Logistics Tracking
AI/ML        Demand prediction · Smart matching · Pricing engine
Auth         JWT · Aadhaar OTP verification
DevOps       Docker · GitHub Actions · Vercel / AWS
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/TeamWasuli/krishisetu.git
cd krishisetu

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# → Add your MongoDB URI, Firebase config, Razorpay keys, Google Maps API key

# Run development server
npm run dev
```

> **Quick preview:** Visit **[krishi-setu-six.vercel.app](https://krishi-setu-six.vercel.app/)** to explore the live UI prototype directly in your browser — no install required.
>
> ⚠️ Note: This prototype demonstrates the UI/UX flow only. Full backend functionality is currently under active development.

---

## 👥 Team Wasuli

> *Agriculture · Innovation · Impact*

Built with 🌾 for **Ideathon 2026 at NIT Durgapur**

---

## 📄 License

This project is submitted as part of Ideathon 2026, NIT Durgapur.
© 2026 Team Wasuli · All rights reserved.

---

<div align="center">

**🌾 KrishiSetu — Because every farmer deserves a fair price.**

*Star ⭐ this repo if you believe in fair food systems.*

</div>
