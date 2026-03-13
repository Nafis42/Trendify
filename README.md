# Trendify 🛒

A full-stack e-commerce web application built with the MERN stack, featuring a fully functional storefront, secure payments, and an admin dashboard for managing products and tracking sales.

![App Screenshot](./frontend/public/Trendify1.png)


---

## Features

- 🔐 **Authentication** — Secure JWT-based login and signup with access & refresh tokens
- 🛍️ **Product & Category Management** — Add, edit, and delete products with image uploads
- 🛒 **Shopping Cart** — Full cart functionality with quantity control
- 💳 **Stripe Payments** — Integrated checkout with real payment processing
- 🏷️ **Coupon Code System** — Discount codes at checkout
- 👑 **Admin Dashboard** — Manage products, view orders, and track revenue
- 📊 **Sales Analytics** — Visual insights into store performance
- ⚡ **Redis Caching** — Fast data retrieval using Upstash Redis
- ☁️ **Cloudinary Integration** — Cloud-based image storage and delivery
- 🎨 **Responsive UI** — Clean design built with Tailwind CSS

---

## Tech Stack

**Frontend:** React, Tailwind CSS, Zustand  
**Backend:** Node.js, Express.js  
**Database:** MongoDB Atlas  
**Cache:** Redis (Upstash)  
**Payments:** Stripe  
**Image Storage:** Cloudinary  
**Auth:** JWT (Access + Refresh Tokens)

---

## Getting Started

### Prerequisites
- Node.js (v18+)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/Nafis42/Trendify.git
cd Trendify

# Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000
MONGO_URI=your_mongodb_uri

UPSTASH_REDIS_URL=your_upstash_redis_url

ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

STRIPE_SECRET_KEY=your_stripe_secret_key
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

### Run Locally

```bash
# Build the app
npm run build

# Start the server
npm run start
```

Visit `http://localhost:5000` in your browser.

---

## Project Structure

```
Trendify/
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── lib/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── stores/
└── package.json
```

![App Screenshot](./frontend/public/Trendify2.png)