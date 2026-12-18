<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:f77f00,50:fcbf49,100:eae2b7&height=160&section=header&text=Laksana&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Spotted%20a%20broken%20road%3F%20Report%20it%20in%20a%20minute%20%F0%9F%9A%A7&descAlignY=60&descSize=16" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Leaflet-maps-199900?style=for-the-badge&logo=leaflet&logoColor=white" />
  <img src="https://img.shields.io/badge/Recharts-charts-ff7300?style=for-the-badge" />
</p>

## 🚧 What is Laksana?

Laksana is a **public infrastructure reporting app**. Citizens can report potholes, blocked drains, dead street lights, or broken sidewalks, pin the exact spot on a map, and follow the report until it is fixed. Admins see every report in one dashboard and update its status.

This repo is the **frontend**. The API lives in [laksana-be](https://github.com/dindawijayanto/laksana-be).

## ✨ Features

**For citizens 🙋**
- 📝 **Report form:** pick a category, pin the location on a map, describe the damage, and rate severity from 1 to 5
- 🗺️ **Dashboard map** of reports around you
- 📂 **My Reports:** follow each report from *pending* → *in progress* → *done* (or *rejected*)
- 👤 Register, log in, and edit your profile

**For admins 🛠️**
- 📊 **Admin dashboard** with charts: totals per status, urgent reports (severity 4–5), and reports per category
- ✅ Update the status of any report

Categories include roads & bridges, drainage, street lighting, sidewalks, public facilities, public buildings, and utilities.

## 🚀 Run it locally

```bash
git clone https://github.com/dindawijayanto/laksana-fe.git
cd laksana-fe
npm install
cp .env.example .env
npm run dev
```

Run [laksana-be](https://github.com/dindawijayanto/laksana-be) too, and point the API base URL in `src/api.jsx` (or `VITE_API_URL`) to it.

## 🛠️ Tech stack

<p align="left"><img src="https://skillicons.dev/icons?i=react,vite,tailwind" /></p>

React · Vite · Tailwind CSS · React Router · Axios · React Leaflet · Recharts

## 👥 Team

Built with [Keiza](https://github.com/dindawijayanto/laksana-fe/graphs/contributors) as a team project. 🧡
