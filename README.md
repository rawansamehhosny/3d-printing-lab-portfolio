# 🖨️ 3D Printing Lab Portfolio

A portfolio and gallery website for a 3D printing lab, with a password-protected admin area for uploading and managing printed models. The backend is written in **TypeScript** with **Hono**, data lives in **MongoDB**, and media goes to cloud storage.

🔗 **Live:** [3d-printing-lab-portfolio.vercel.app/gallery](https://3d-printing-lab-portfolio.vercel.app/gallery)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

---

## ✨ Features

- 🖼️ **Public gallery** of printed models, with a detail page per model
- 🔐 **Secure admin login** using cookie-based sessions
- ⬆️ **Model uploads** with images stored in cloud storage (Cloudinary / Supabase)
- 🗑️ **Admin management**: delete models from the dashboard
- 🗄️ **MongoDB + Mongoose** for model metadata
- 🐳 **Dockerfile** included; deployed on **Vercel**

## 🔌 Routes

| Method | Route | Description |
|---|---|---|
| `GET` | `/` | Landing page |
| `GET` | `/gallery` | All models |
| `GET` | `/model/:id` | Model details |
| `GET` / `POST` | `/login-secure` | Admin login |
| `GET` | `/admin` | Admin dashboard |
| `POST` | `/upload` | Upload a new model |
| `GET` | `/delete/:id` | Delete a model |

## 📁 Structure

```
backend/
├── src/
│   ├── models/      # Mongoose models
│   └── index.ts     # Hono app: routes, auth, uploads
├── public/uploads/
├── Dockerfile
├── vercel.json
└── tsconfig.json
```

## 🚀 Run locally

```bash
cd backend
npm install
# create a .env with your MongoDB, Cloudinary and Supabase credentials
npm run dev        # tsx watch src/index.ts
```

Production build:

```bash
npm run build && npm start
```

---

👩‍💻 [Rawan Sameh](https://github.com/rawansamehhosny) · [LinkedIn](https://www.linkedin.com/in/rawan-sameh-hosny/)
