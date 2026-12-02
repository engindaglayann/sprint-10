# Kampüs Etkinlikleri — Sprint 10 (Kayıt, Giriş ve JWT)

- **Öğrenci Adı:** Engin Dağlayan  
- **Öğrenci Numarası:** 2416501069  
- **Canlı Frontend Linki (Vercel):** [https://engindaglayan-frontend.vercel.app](https://engindaglayan-frontend.vercel.app)  

---

## 🏗️ Proje Mimarisi

Sprint 10 kapsamında API'ye kullanıcı kaydı (`POST /auth/register`), giriş (`POST /auth/login`), kimlik doğrulama (`GET /auth/me`), JWT middleware koruması ve etkinliklerde `owner` sahiplik kontrolü eklenmiştir. Okuma (`GET`) istekleri herkese açık kalırken yazma (`POST`, `PATCH`, `DELETE`) istekleri geçerli Bearer token ve sahiplik gerektirir.

```
sprint-10/
├── frontend/               # React + Vite
└── backend/                # Node.js + Express + Mongoose REST API (Port: 3000)
    ├── src/
    │   ├── app.js          # Express app, middleware, /auth ve /events route eşleşmeleri
    │   ├── server.js       # Sunucu başlatıcı (.env okur, JWT_SECRET yoksa durur)
    │   ├── db.js           # Mongoose bağlantı modülü export'u
    │   ├── config/
    │   │   └── db.js       # DB modülü
    │   ├── middleware/
    │   │   └── auth.js     # Bearer JWT doğrulama middleware'i (jwt.verify)
    │   ├── utils/
    │   │   └── date.js     # GG-AA-YYYY ↔ Date dönüşüm ve todayStart yardımcıları
    │   ├── models/
    │   │   ├── db.js       # Veritabanı bağlantı modülü
    │   │   ├── user-model.js # Mongoose User Şeması (bcryptjs hash, toJSON ile passwordHash gizli)
    │   │   ├── event.js    # Mongoose Event Şeması (owner: ObjectId ref User)
    │   │   └── event-model.js
    │   ├── routes/
    │   │   ├── auth-routes.js  # /auth/register, /auth/login, /auth/me
    │   │   └── event-routes.js # /events rotaları (POST, PATCH, DELETE auth korumalı)
    │   ├── controllers/
    │   │   ├── auth-controller.js  # register, login, me
    │   │   └── event-controller.js # getEvents, getUpcomingEvents, getEventById, createEvent, updateEvent, deleteEvent
    │   ├── seed.js         # npm run seed (seed kullanıcısı + 6 etkinlik)
    │   ├── test-sprint10.js # Otomatik uçtan uca doğrulama scripti
    │   └── data/
    │       └── seed-events.js
    ├── requests/
    │   ├── kampus-api.json # Postman Collection v2.1 (Sprint 10: 37 istek)
    │   └── run-results.json # Newman test çalıştırma sonuçları (37 istek, 82 assertion, 0 hata)
    ├── .env.example        # PORT, MONGODB_URI, JWT_SECRET, JWT_EXPIRES_IN
    ├── .gitignore          # node_modules ve .env engellemesi
    ├── package.json        # Paket bağımlılıkları (bcryptjs, jsonwebtoken dahil)
    └── README.md           # Backend REST API sözleşmesi ve çalıştırma kılavuzu
```

---

## 🚀 Hızlı Başlangıç

### Backend'i Çalıştırma
```bash
cd backend
npm install
cp .env.example .env   # MONGODB_URI ve güçlü bir JWT_SECRET değerini girin
npm run seed           # Veritabanını temizler, 1 seed kullanıcısı ve 6 etkinlik ekler
npm run dev            # Geliştirme sunucusunu başlatır (JWT_SECRET yoksa başlamaz)
```
Sunucu `http://localhost:3000` adresinde çalışmaya başlar.

### Testleri Çalıştırma 
- Otomatik doğrulama testi:
  ```bash
   cd backend
  npm test
  ```
- Newman ile Postman koleksiyonu (sunucu `npm run dev` ile çalışırken):
  ```bash
  cd backend
  newman run requests/kampus-api.json
  ```
  **Sonuç:** 37 istek, 82 assertion, 0 hata!

---

## 📜 REST API Sözleşmesi

### Auth Endpoint'leri
| Yöntem | Endpoint | Yetki | Başarılı | Hata |
|---|---|---|---|---|
| `POST` | `/auth/register` | Herkese açık | `201` · user (`passwordHash` yok) | `400`, `409` |
| `POST` | `/auth/login` | Herkese açık | `200` · `{ token, user }` | `400`, `401` |
| `GET` | `/auth/me` | `Bearer <token>` | `200` · user | `401` |

### Etkinlik Endpoint'leri
| Yöntem | Endpoint | Yetki | Başarılı | Hata |
|---|---|---|---|---|
| `GET` | `/health` | Herkese açık | `200` | — |
| `GET` | `/events ?search= & ?category=` | Herkese açık | `200` | — |
| `GET` | `/events/upcoming` | Herkese açık | `200` · tarihe göre sıralı | — |
| `GET` | `/events/:id` | Herkese açık | `200` | `404` |
| `POST` | `/events` | `Bearer <token>` | `201` · `owner` token'dan | `400`, `401` |
| `PATCH` | `/events/:id` | `Bearer <token>` + sahip | `200` · güncel kayıt | `400`, `401`, `403`, `404` |
| `DELETE` | `/events/:id` | `Bearer <token>` + sahip | `204` · gövde yok | `401`, `403`, `404` |

Hata yanıtı formatı:
```json
{
  "error": {
    "message": "…"
  }
}
```
