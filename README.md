# MERN E-Commerce 2026

A full-stack e-commerce platform built with the MERN stack (MongoDB, Express, React, Node.js), featuring Clerk authentication, Razorpay payments, and Cloudinary image management.

**Author:** Sheikh Noor Abdullah

---

## Tech Stack

### Frontend (`/client`)
| Technology | Purpose |
|---|---|
| React 19 + TypeScript | UI framework |
| Vite | Build tool & dev server |
| Tailwind CSS v4 | Styling |
| shadcn/ui + Radix UI | Component library |
| React Router v7 | Client-side routing |
| Zustand | State management |
| Clerk React | Authentication |
| Axios | HTTP client |
| Sonner | Toast notifications |
| next-themes | Dark/light mode |

### Backend (`/server`)
| Technology | Purpose |
|---|---|
| Node.js + Express v5 | Server framework |
| TypeScript + tsx | Language & runtime |
| MongoDB + Mongoose | Database & ODM |
| Clerk Express | Auth middleware |
| Cloudinary | Image upload & storage |
| Razorpay | Payment gateway |
| Multer | File upload handling |
| Zod | Schema validation |
| Morgan | HTTP request logging |

---

## Features

### Customer
- Browse products with filters (category, color, size)
- Product detail page with image gallery and related products
- Cart management (add, update, remove items)
- Wishlist
- Checkout with **Razorpay** payment
- Checkout with loyalty points
- Order history & order details
- Saved addresses
- Profile management

### Admin
- Dashboard with overview stats
- Product management (create, edit, delete) with image uploads via Cloudinary
- Category management
- Promo code management
- Banner/settings management
- Order management

### Auth (Clerk)
- Secure sign-up / sign-in
- Role-based access (admin vs customer)
- Protected & public-only routes

---

## Project Structure

```
mern-ecommerce-2026/
├── client/                  # React frontend
│   └── src/
│       ├── components/
│       │   ├── admin/       # Admin UI components
│       │   ├── customer/    # Customer UI components
│       │   ├── auth/        # Route guards & layouts
│       │   ├── layout/      # Admin & customer layouts
│       │   └── ui/          # shadcn base components
│       ├── features/
│       │   ├── auth/        # Auth store & bootstrap
│       │   └── customer/    # Products, cart, orders, wishlist, profile
│       ├── lib/             # Axios instance, types, utils, env
│       ├── router.tsx       # App routes
│       └── App.tsx
│
└── server/                  # Express backend
    └── src/
        ├── models/          # Mongoose models
        │   ├── User.ts
        │   ├── Product.ts
        │   ├── Category.ts
        │   ├── Cart.ts
        │   ├── Wishlist.ts
        │   ├── Order.ts
        │   ├── Banner.ts
        │   └── Promo.ts
        ├── routes/
        │   ├── admin/       # Dashboard, products, orders, promos, settings
        │   ├── customer/    # Home, products, cart, checkout, orders, address
        │   └── auth/        # Auth routes
        ├── middleware/      # Auth, error handler, 404
        ├── utils/           # Cloudinary, Razorpay, AppError, asyncHandler
        ├── db.ts            # MongoDB connection
        └── server.ts        # Entry point
```

---

## Getting Started

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)
- Clerk account — [clerk.com](https://clerk.com)
- Cloudinary account — [cloudinary.com](https://cloudinary.com)
- Razorpay account — [razorpay.com](https://razorpay.com)

---

### 1. Clone the repository

```bash
git clone https://github.com/SheikhNoorAbdullah/mern-ecommerce-2026.git
cd mern-ecommerce-2026
```

---

### 2. Configure environment variables

#### `server/.env`
```env
PORT=4000
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
MONGO_URI=your_mongodb_connection_string

# Clerk
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Admin
ADMIN_EMAILS=your_admin_email@example.com

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Razorpay
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

#### `client/.env`
```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_BACKEND_URL=http://localhost:4000
```

---

### 3. Install dependencies

```bash
# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

---

### 4. Run the development servers

```bash
# Terminal 1 — start backend
cd server
npm run dev

# Terminal 2 — start frontend
cd client
npm run dev
```

- Frontend: [http://localhost:5173](http://localhost:5173)
- Backend: [http://localhost:4000](http://localhost:4000)

---

### 5. Build for production

```bash
# Build backend
cd server
npm run build
npm start

# Build frontend
cd client
npm run build
npm run preview
```

---

## API Overview

| Prefix | Scope | Description |
|---|---|---|
| `/api/auth` | Public | Clerk webhook sync, user registration |
| `/api/customer/home` | Customer | Banners & featured products |
| `/api/customer/products` | Customer | Product listing & details |
| `/api/customer/cart` | Customer | Cart & wishlist |
| `/api/customer/checkout` | Customer | Razorpay payment initiation & verification |
| `/api/customer/checkout-with-points` | Customer | Loyalty points checkout |
| `/api/customer/orders` | Customer | Order history |
| `/api/customer/address` | Customer | Saved addresses |
| `/api/customer/promo` | Customer | Validate promo codes |
| `/api/admin/dashboard` | Admin | Stats & overview |
| `/api/admin/products` | Admin | Product & category CRUD |
| `/api/admin/orders` | Admin | Order management |
| `/api/admin/promos` | Admin | Promo code CRUD |
| `/api/admin/settings` | Admin | Banner management |

---

## Author

**Sheikh Noor Abdullah**

- GitHub: [@SheikhNoorAbdullah](https://github.com/SheikhNoorAbdullah)
- Email: sheikhnoorabdullah@gmail.com

---

## License

This project is licensed under the [ISC License](LICENSE).
