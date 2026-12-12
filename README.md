# Full-Stack MERN E-Commerce Platform & Admin Panel

A full-stack e-commerce web application built with **React + Vite + Tailwind CSS** (customer storefront and admin dashboard) and an **Express + MongoDB + Cloudinary** REST API supporting **JWT authentication**, **Cash on Delivery**, **Stripe**, and **Razorpay** payments.

---

## Architecture

```text
project_1/
├── frontend/    # Customer storefront (React 18, Vite, Tailwind CSS, React Router, Axios)
├── admin/       # Admin dashboard for catalog & order management (React 18, Vite, Tailwind CSS)
└── backend/     # Express REST API, MongoDB models, Cloudinary uploads, Stripe & Razorpay
```

### Backend API Modules (`backend/routes/`)
- `/api/user` — Customer registration, login, and admin authentication (`JWT`)
- `/api/product` — Product listing, single product details, add, and remove (with `multer` + `cloudinary`)
- `/api/cart` — Persistent user cart operations (`add`, `update`, `get`)
- `/api/order` — Order placement (COD, Stripe, Razorpay), Stripe/Razorpay verification, user orders, and admin status management

---

## Local Setup

### 1. Configure Environment Variables

Copy each `.env.example` to `.env` in `backend/`, `frontend/`, and `admin/`:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
cp admin/.env.example admin/.env
```

### 2. Install & Run

```bash
# Terminal 1 — Backend API (default port 4000)
cd backend
npm install
npm run server

# Terminal 2 — Customer Frontend
cd frontend
npm install
npm run dev

# Terminal 3 — Admin Dashboard
cd admin
npm install
npm run dev
```

---

## License

Licensed under the [MIT License](./LICENSE).