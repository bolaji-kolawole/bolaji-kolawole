<div align="center">

# Bolaji Kolawole

**Full Stack & Platform Engineer**

[![Portfolio](https://img.shields.io/badge/Portfolio-bolaji--kolawole.netlify.app-00D4B4?style=flat-square&logo=netlify&logoColor=white)](https://bolaji-kolawole.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-bolajikolawole-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bolajikolawole/)
[![Email](https://img.shields.io/badge/Email-bolaji.kolawole%40outlook.com-0078D4?style=flat-square&logo=microsoft-outlook&logoColor=white)](mailto:bolaji.kolawole@outlook.com)
[![npm](https://img.shields.io/badge/npm-logistics--route-CB3837?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/package/logistics-route)

Lagos, Nigeria &nbsp;·&nbsp; Open to remote roles worldwide

</div>

---

## About

Full Stack & Platform Engineer with **5+ years of experience** building scalable, transaction-heavy software systems across payments, e-commerce, logistics, and operational platforms. I own products end-to-end — from architecture design to deployment, monitoring, and production support.

My core stack spans **TypeScript, Node.js, and React** on the JavaScript side, and **PHP with Laravel** on the backend. I also build cross-platform mobile apps with **React Native**, and have published an open source package on npm.

---

## 🛠 Tech Stack

**Languages**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Mobile**
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)

**Backend — JS**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

**Backend — PHP**
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)

**Databases & ORM**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**Infrastructure**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**APIs & Integrations**
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
`Paystack` `Flutterwave` `Stripe` `Google Maps API` `Twilio`

**AI / ML**
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
`Vector Search` `Image Similarity` `OpenAI APIs`

---

## 📦 Open Source

### [`logistics-route`](https://www.npmjs.com/package/logistics-route)

> Zero-dependency TypeScript engine for estimating real-world logistics shipping distances.

[![npm version](https://img.shields.io/npm/v/logistics-route?style=flat-square&color=00D4B4)](https://www.npmjs.com/package/logistics-route)
[![license](https://img.shields.io/npm/l/logistics-route?style=flat-square&color=F5A623)](https://www.npmjs.com/package/logistics-route)
![TypeScript](https://img.shields.io/badge/TypeScript-ESM-3178C6?style=flat-square&logo=typescript&logoColor=white)

Uses the **Haversine formula** with a 33% road-circuitry markup to convert GPS coordinates or plain street addresses (via OpenStreetMap Nominatim) into reliable driving-distance approximations — no expensive routing matrix APIs needed.

```bash
npm install logistics-route
```

```ts
import { calculateLogisticsKm, getRouteDistanceBetweenAddresses } from 'logistics-route';

// From GPS coordinates
const km = calculateLogisticsKm(6.5244, 3.3792, 9.0579, 7.4951);
// Lagos → Abuja estimated driving distance

// From plain addresses
const route = await getRouteDistanceBetweenAddresses(
  'Lagos, Nigeria',
  'Port Harcourt, Nigeria'
);
console.log(`${route.originName} → ${route.destName}: ${route.kilometers} km`);
```

**Features:** ⚡ Zero dependencies &nbsp;·&nbsp; 📐 Haversine formula &nbsp;·&nbsp; 🗺️ OpenStreetMap geocoding &nbsp;·&nbsp; 🔷 Fully type-safe &nbsp;·&nbsp; 🧪 Jest test coverage

---

## 🚀 Featured Projects

| Project | Stack | Links |
|---|---|---|
| **GoWork** — Hyper-local entrepreneur marketplace connecting businesses with nearby customers via configurable radius discovery | `PHP` `Laravel` `Google Maps API` `MySQL` `Paystack` | — |
| **GeoConnect** — Cross-platform mobile app for real-time hyper-local commerce and order tracking | `React Native` `NativeWind` `Expo` `Firebase` `Push Notifications` | — |
| **IntraExpress Logistics** — Landing page + full admin dashboard for shipment tracking and operations management | `React` `TypeScript` `Node.js` `MySQL` | [↗ Live](https://intraexpress.ng/) |
| **Ecowaste** — Multi-role waste management platform with pickup scheduling, recycler networks, and geo-routing | `React` `Node.js` `PostgreSQL` `Google Maps API` `Twilio` | [↗ Live](https://ecowaste.intraexpress.ng/) |
| **MindSpace** — AI-powered mental wellness platform with guided modules and OpenAI conversations | `React` `TypeScript` `Node.js` `OpenAI API` | [↗ Live](https://mind-space-chat.netlify.app/learn) |
| **Image Search AI** — Neural embedding-based image similarity search engine for e-commerce | `Python` `TensorFlow` `Vector Search` | [⌥ GitHub](https://github.com/bolaji-kolawole/image-search-ai) |
| **Full E-commerce Suite** — Storefront + barcode POS + admin + inventory with AI image search | `React` `Laravel` `PHP` `MySQL` `Paystack` | — |
| **Webhook Payment Reconciliation Engine** — Idempotent async payment reconciliation with retry orchestration | `TypeScript` `Node.js` `MySQL` `Flutterwave` | — |

---

## 💼 Experience

```
Software Engineer        Intrasoft · Remote          Feb 2024 – Present
Full Stack Engineer      Intrasoft · Lagos            Feb 2023 – Jan 2024
Web Developer            GoWork · Remote              Aug 2022 – Feb 2023
Freelance Developer      Independent · Remote         2020 – 2022
Software Dev Intern      Lagos, Nigeria               2019 – 2020
```

---

## 🎓 Education & Credentials

- **Universal AI Certification** — Artificial Intelligence, Machine Learning & AI Systems
- **BSc Computer Science** — National Open University of Nigeria (NOUN) · 2019–Present
- **National Diploma** — The Polytechnic of Ibadan · 2015–2017

---

## 📬 Let's build something

I'm open to full-time remote roles, contract work, and interesting technical collaborations.

**[→ View Portfolio](https://bolaji-kolawole.netlify.app/)** &nbsp;&nbsp; **[→ Connect on LinkedIn](https://www.linkedin.com/in/bolajikolawole/)** &nbsp;&nbsp; **[→ Send Email](mailto:bolaji.kolawole@outlook.com)**
