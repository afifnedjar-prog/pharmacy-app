# Pharmacy Management System - Backend Structure

## Project Setup Complete! ✅

The backend for your pharmacy medication inventory management system has been created. Here's what's been set up:

### 📁 Project Structure

```
pharmacy-app/
├── src/
│   ├── server.js                          # Main Express server
│   ├── controllers/
│   │   ├── authController.js              # Authentication logic
│   │   ├── medicationController.js        # Medication CRUD operations
│   │   ├── inventoryController.js         # Inventory management
│   │   └── prescriptionController.js      # Prescription handling
│   ├── models/
│   │   ├── User.js                        # User schema (Doctor/Pharmacist)
│   │   ├── Medication.js                  # Medication schema
│   │   ├── Inventory.js                   # Inventory tracking schema
│   │   └── Prescription.js                # Prescription schema
│   ├── routes/
│   │   ├── auth.js                        # Auth endpoints
│   │   ├── users.js                       # User management endpoints
│   │   ├── medications.js                 # Medication endpoints
│   │   ├── inventory.js                   # Inventory endpoints
│   │   └── prescriptions.js               # Prescription endpoints
│   └── middleware/
│       └── auth.js                        # JWT authentication & role-based access
├── package.json                           # Dependencies
├── .env.example                           # Environment variables template
├── .gitignore                             # Git ignore rules
└── README.md                              # API documentation

```

## 🚀 Quick Start

1. **Install dependencies**:
```bash
cd pharmacy-app
npm install
```

2. **Set up environment variables**:
```bash
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret
```

3. **Ensure MongoDB is running**

4. **Start the development server**:
```bash
npm run dev
```

Server will run on `http://localhost:5000`

## 🔑 Key Features Implemented

### Authentication & Authorization
- ✅ User registration for doctors and pharmacists
- ✅ JWT-based login
- ✅ Role-based access control (RBAC)
- ✅ Password hashing with bcryptjs

### Medication Management
- ✅ CRUD operations for medications
- ✅ Psychotropic drug tracking
- ✅ Expiry date management
- ✅ Dosage and manufacturer information

### Inventory System
- ✅ Real-time inventory tracking
- ✅ Low stock alerts
- ✅ Stock reorder management
- ✅ Location tracking
- ✅ Automatic status updates (in-stock/low-stock/out-of-stock)

### Prescription Management
- ✅ Create prescriptions (doctors only)
- ✅ View pending prescriptions (pharmacists)
- ✅ Dispense prescriptions with inventory verification
- ✅ Prescription history tracking
- ✅ Expiry date validation

### Real-time Updates
- ✅ Socket.io integration for live inventory updates
- ✅ Real-time prescription status changes

## 📋 API Endpoints Summary

### Auth
- `POST /api/auth/register` - Register
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Current user

### Medications
- `GET /api/medications` - List all
- `POST /api/medications` - Create (admin)
- `PUT /api/medications/:id` - Update (admin)
- `GET /api/medications/list/psychotropic` - Get psychotropic drugs

### Inventory
- `GET /api/inventory` - All inventory
- `GET /api/inventory/items/low-stock` - Low stock items
- `PUT /api/inventory/update` - Update stock

### Prescriptions
- `POST /api/prescriptions` - Create (doctor)
- `GET /api/prescriptions/pending` - Pending (pharmacist)
- `PUT /api/prescriptions/:id/dispense` - Dispense (pharmacist)
- `PUT /api/prescriptions/:id/cancel` - Cancel

## 🔐 User Roles

| Role | Permissions |
|------|---|
| Doctor | Create prescriptions, view medications |
| Pharmacist | View prescriptions, dispense, manage inventory |
| Admin | Full access to all operations |

## ⚙️ Environment Variables

Required in `.env`:
- `PORT` - Server port (default: 5000)
- `MONGODB_URI` - MongoDB connection string
- `JWT_SECRET` - Secret key for JWT signing
- `JWT_EXPIRE` - Token expiration time (default: 7d)
- `CORS_ORIGIN` - Frontend URL for CORS

## 🧪 Testing the API

Use Postman or curl to test endpoints. Example:

```bash
# Register a doctor
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "doctor@pharmacy.com",
    "password": "password123",
    "role": "doctor",
    "licenseNumber": "DOC123456"
  }'

# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "doctor@pharmacy.com",
    "password": "password123"
  }'
```

## 📝 Next Steps

1. Install dependencies: `npm install`
2. Set up MongoDB (local or MongoDB Atlas)
3. Configure `.env` file with your MongoDB URI and JWT secret
4. Run `npm run dev` to start the backend
5. Build the React frontend to consume these APIs
6. Set up Socket.io in the frontend for real-time updates

## 📚 Technologies Used

- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Token-based authentication
- **bcryptjs** - Password hashing
- **Socket.io** - Real-time communication
- **CORS** - Cross-origin resource sharing
- **express-validator** - Input validation

Enjoy your pharmacy management system! 🏥
