# Pharmacy Management System - Backend API

A comprehensive Node.js/Express API for managing medication inventory, prescriptions, and user authentication in a pharmacy setting.

## Features

- **User Authentication**: Register and login for doctors and pharmacists
- **Role-Based Access Control**: Different permissions for doctors, pharmacists, and admins
- **Medication Management**: Add, update, delete, and view medications including psychotropic drugs
- **Inventory Tracking**: Real-time inventory management with low stock alerts
- **Prescription Management**: Create, dispense, and track prescriptions
- **Real-time Updates**: Socket.io integration for live inventory updates

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

## Installation

1. Clone the repository and navigate to the project directory
2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory (copy from `.env.example`):
```bash
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/pharmacy-db
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=7d
CORS_ORIGIN=http://localhost:3000
```

4. Start MongoDB service

5. Run the development server:
```bash
npm run dev
```

The server will start on `http://localhost:5000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user (doctor/pharmacist)
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user profile (requires token)

### Users
- `GET /api/users` - Get all users (admin only)
- `GET /api/users/:id` - Get user by ID
- `GET /api/users/role/doctor` - Get all doctors
- `GET /api/users/role/pharmacist` - Get all pharmacists
- `PUT /api/users/:id` - Update user profile
- `PUT /api/users/:id/deactivate` - Deactivate user (admin only)

### Medications
- `GET /api/medications` - Get all medications (paginated)
- `GET /api/medications/:id` - Get medication by ID
- `GET /api/medications/list/psychotropic` - Get psychotropic medications
- `POST /api/medications` - Create medication (admin only)
- `PUT /api/medications/:id` - Update medication (admin only)
- `DELETE /api/medications/:id` - Delete medication (admin only)

### Inventory
- `GET /api/inventory` - Get all inventory items
- `GET /api/inventory/items/low-stock` - Get low stock items
- `GET /api/inventory/medication/:medicationId` - Get inventory by medication
- `POST /api/inventory` - Create inventory item (admin only)
- `PUT /api/inventory/update` - Update inventory (add/subtract stock)

### Prescriptions
- `POST /api/prescriptions` - Create prescription (doctor only)
- `GET /api/prescriptions/pending` - Get pending prescriptions (pharmacist)
- `GET /api/prescriptions/:id` - Get prescription by ID
- `GET /api/prescriptions/doctor/:doctorId` - Get prescriptions by doctor
- `PUT /api/prescriptions/:prescriptionId/dispense` - Dispense prescription (pharmacist only)
- `PUT /api/prescriptions/:id/cancel` - Cancel prescription

## User Roles

### Doctor
- Create prescriptions
- View medication information
- Track their prescriptions

### Pharmacist
- View pending prescriptions
- Dispense prescriptions
- Manage inventory levels
- View all medications and inventory

### Admin
- Manage all users
- Create and manage medications
- Create and manage inventory
- View all data

## Authentication

All protected endpoints require a JWT token in the Authorization header:
```
Authorization: Bearer <token>
```

## Real-time Features

The API uses Socket.io for real-time inventory updates. Connect to the server and subscribe to inventory channels:

```javascript
socket.emit('subscribe-inventory', medicationId);
socket.on('inventory-updated', (data) => {
  console.log('Inventory updated:', data);
});
```

## Project Structure

```
src/
├── server.js              # Main entry point
├── controllers/           # Business logic
├── models/                # MongoDB schemas
├── routes/                # API routes
├── middleware/            # Custom middleware
└── utils/                 # Helper functions
```

## Error Handling

The API returns standard HTTP status codes:
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Server Error

## Development

For development with auto-reload:
```bash
npm run dev
```

## Next Steps

- Build the React frontend
- Add email notifications for low stock
- Implement advanced reporting
- Add audit logging
- Create admin dashboard

## License

MIT
