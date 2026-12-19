# JetStream Airline System - Microservices API

A microservices-based airline management system built with Node.js, Express, and MySQL, following a clean architecture pattern.

## 🛠️ System Architecture

The system is composed of two main microservices:

### 1. Flight Service
Manages flight-related operations including:
- Flight scheduling and management
- Flight status updates
- Seat availability
- Flight search and filtering

**Tech Stack:**
- Node.js with Express
- MySQL with Sequelize ORM
- Winston for logging
- RESTful API architecture

### 2. Flight Booking Service
Handles booking-related operations including:
- Booking creation and management
- Payment processing
- Booking status updates
- Email notifications
- Integration with Flight Service

**Tech Stack:**
- Node.js with Express
- MySQL with Sequelize ORM
- Axios for inter-service communication
- Node-cron for scheduled tasks
- RESTful API architecture

## 🚀 Getting Started

### Prerequisites
- Node.js (v14+)
- MySQL (v8.0+)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/MuhammadYaafay/JetStream-Airline_Management_System_MicroServices_API.git
   cd JetStream-AirlineSystem_MicroServices_API_Nodejs
   ```

2. **Setup Flight Service**
   ```bash
   cd Flight-Service
   npm install
   cp .env.example .env  # Update the .env with your configuration
   npx sequelize db:create
   npx sequelize db:migrate
   npm run dev
   ```

3. **Setup Flight Booking Service**
   ```bash
   cd ../Flight-Booking-Service
   npm install
   cp .env.example .env  # Update the .env with your configuration
   npx sequelize db:create
   npx sequelize db:migrate
   npm run dev
   ```

## 📦 Project Structure

### Flight Service
```
src/
├── config/         # Configuration files
├── controllers/    # Request handlers
├── middlewares/    # Custom middlewares
├── migrations/     # Database migrations
├── models/         # Sequelize models
├── repositories/   # Data access layer
├── routes/         # API routes
├── services/       # Business logic
└── utils/          # Helper functions
```

### Flight Booking Service
```
src/
├── config/         # Configuration files
├── controllers/    # Request handlers
├── middlewares/    # Custom middlewares
├── migrations/     # Database migrations
├── models/         # Sequelize models
├── services/       # Business logic
└── utils/          # Helper functions
```

## 🌐 API Documentation

### Flight Service
- Base URL: `http://localhost:3000/api/v1/flights`
- Endpoints:
  - `GET /` - List all flights
  - `POST /` - Create a new flight
  - `GET /:id` - Get flight details
  - `PATCH /:id` - Update flight details
  - `DELETE /:id` - Cancel a flight

### Flight Booking Service
- Base URL: `http://localhost:4000/api/v1/bookings`
- Endpoints:
  - `POST /` - Create a new booking
  - `GET /:id` - Get booking details
  - `PATCH /:id` - Update booking status
  - `GET /user/:userId` - Get user's bookings

## 🔒 Environment Variables

### Flight Service
```
PORT=3000
DB_USER=your_db_user
DB_PASS=your_db_password
DB_NAME=flight_service_db
DB_HOST=localhost
DB_PORT=3306
JWT_SECRET=your_jwt_secret
```

### Flight Booking Service
```
PORT=4000
DB_USER=your_db_user
DB_PASS=your_db_password
DB_NAME=booking_service_db
DB_HOST=localhost
DB_PORT=3306
FLIGHT_SERVICE_URL=http://localhost:3000
JWT_SECRET=your_jwt_secret
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

Released under the ISC License.

## 🙏 Acknowledgments

- Built with ❤️ using Node.js and Express
- Database powered by MySQL
- Documentation generated with Markdown