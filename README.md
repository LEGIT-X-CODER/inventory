# 📦 Inventory Management System

A full-stack inventory management system with role-based access control, real-time updates, and comprehensive audit logging.

## 🌟 Features

- **🔐 Authentication & Authorization** - Secure JWT-based auth with role-based permissions
- **📦 Product Management** - Add, edit, delete, and track inventory items
- **📊 Dashboard** - Real-time inventory overview and statistics
- **📝 Audit Logs** - Complete history of all inventory changes
- **👥 User Roles** - Admin, Manager, and Viewer roles with different permissions
- **🎨 Modern UI** - Beautiful, responsive interface built with React and Tailwind CSS
- **🔒 Security** - Row Level Security (RLS) with Supabase

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Axios** - HTTP client
- **React Router** - Navigation

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **Supabase** - Database & Auth
- **JWT** - Authentication
- **Joi** - Validation

### Database
- **PostgreSQL** (via Supabase)
- **Row Level Security** (RLS)
- **Real-time subscriptions**

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Supabase account (free tier works!)

### 1. Clone the Repository

```bash
git clone https://github.com/LEGIT-X-CODER/inventory.git
cd inventory
```

### 2. Setup Backend

```bash
# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Edit .env with your Supabase credentials
# Get them from: https://app.supabase.com/project/_/settings/api
```

### 3. Setup Database

1. Go to your Supabase project
2. Navigate to SQL Editor
3. Run `schema.sql` to create tables
4. Run `policies.sql` to set up security policies

### 4. Setup Frontend

```bash
cd frontend
npm install

# Copy environment variables
cp .env.example .env

# Edit .env with your backend URL
```

### 5. Run the Application

**Terminal 1 - Backend:**
```bash
npm run dev
# Backend runs on http://localhost:5000
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
# Frontend runs on http://localhost:5173
```

### 6. Access the Application

Open your browser and go to: **http://localhost:5173**

## 📁 Project Structure

```
inventory/
├── frontend/                 # React Frontend
│   ├── src/
│   │   ├── api/             # API client setup
│   │   ├── components/      # Reusable UI components
│   │   ├── context/         # React Context (Auth)
│   │   ├── layouts/         # Page layouts
│   │   ├── pages/           # Route pages
│   │   ├── types/           # TypeScript types
│   │   └── utils/           # Helper functions
│   ├── package.json
│   └── vite.config.ts
│
├── src/                     # Backend
│   ├── config/              # Database config
│   ├── controllers/         # Business logic
│   ├── middleware/          # Express middleware
│   ├── routes/              # API routes
│   └── server.js            # Entry point
│
├── schema.sql               # Database schema
├── policies.sql             # RLS policies
├── netlify.toml            # Netlify config
├── DEPLOYMENT.md           # Deployment guide
└── package.json
```

## 🌐 Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

### Quick Deploy to Netlify

1. Push code to GitHub
2. Connect to Netlify
3. Set environment variables
4. Deploy!

### Backend Deployment Options
- **Render.com** (Recommended - Free tier)
- **Railway.app**
- **Heroku**
- **AWS/GCP/Azure**

## 🔑 Environment Variables

### Backend (.env)
```env
PORT=5000
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
JWT_SECRET=your_jwt_secret
```

### Frontend (frontend/.env)
```env
VITE_API_URL=http://localhost:5000
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_anon_key
```

## 👥 User Roles

| Role    | Permissions                          |
|---------|--------------------------------------|
| Admin   | Full access - CRUD all resources     |
| Manager | Create, Read, Update products        |
| Viewer  | Read-only access                     |

## 📊 Database Schema

### Tables
- **users** - User profiles with roles
- **products** - Inventory items
- **inventory_logs** - Audit trail

See `schema.sql` for complete schema.

## 🔒 Security Features

- JWT authentication
- Password hashing (via Supabase Auth)
- Row Level Security (RLS)
- CORS protection
- Helmet.js security headers
- Input validation with Joi
- XSS protection

## 🧪 Testing

```bash
# Backend tests
npm test

# Frontend tests
cd frontend
npm test
```

## 📝 API Documentation

### Authentication
- `POST /auth/signup` - Register new user
- `POST /auth/login` - Login user

### Products
- `GET /products` - Get all products
- `POST /products` - Create product (Admin/Manager)
- `PUT /products/:id` - Update product (Admin/Manager)
- `DELETE /products/:id` - Delete product (Admin only)

### Logs
- `GET /logs` - Get audit logs

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 👨‍💻 Author

**LEGIT-X-CODER**

## 🙏 Acknowledgments

- Supabase for the amazing backend platform
- React team for the awesome library
- Tailwind CSS for beautiful styling

## 📞 Support

For support, email or open an issue in the repository.

---

**Made with ❤️ for inventory management**

