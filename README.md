# Credenz26 Backend

Backend API for Credenz26 event management system built with Express.js, TypeScript, and PostgreSQL.
---
Website - https://www.credenz.co.in/

## Features

- User authentication (signup, login, forgot password)
- Event management (CRUD operations)
- Cart and order management
- Pass system for event access
- Email notifications
- JWT-based authentication

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 5.x
- **Language**: TypeScript
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Validation**: Zod
- **Authentication**: JWT (jsonwebtoken)
- **Password Hashing**: bcryptjs

## Project Structure

```
backend/
├── src/
│   ├── config/          # Database configuration
│   ├── controllers/     # Route controllers
│   ├── routes/          # API routes
│   ├── types/           # TypeScript types and Zod schemas
│   ├── utils/           # Utility functions (email, templates)
│   └── index.ts         # Application entry point
├── prisma/
│   ├── schema.prisma    # Database schema
│   └── migrations/      # Database migrations
└── generated/          # Prisma generated client
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- PostgreSQL database
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Credenz26Backend/backend
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.sample .env
# Edit .env with your database credentials and JWT secret
```

4. Set up the database:
```bash
# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev
```

5. Start the development server:
```bash
npm run dev
```

The server will start on `http://localhost:3000` (or the port specified in your `.env` file).

## API Routes

### Authentication
- `POST /auth/signup` - User registration
- `POST /auth/login` - User login
- `POST /auth/forgot` - Password reset

### Events
- `GET /admin/event` - Get all events
- `POST /admin/event` - Create event (admin)
- `PUT /admin/event/:id` - Update event (admin)
- `DELETE /admin/event/:id` - Delete event (admin)

### Cart
- `GET /cart` - Get user's cart items
- `POST /cart` - Add item to cart
- `PUT /cart/:cartID` - Update cart item
- `DELETE /cart/:cartID` - Remove cart item

### Orders
- `GET /price` - Calculate order price
- `POST /confirm` - Confirm order

### Pass
- `GET /pass` - Check if user has a pass
- `POST /pass` - Buy a pass

## Environment Variables

Create a `.env` file in the `backend/` directory with the following variables:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/credenz26"
JWT_SECRET="your-secret-key"
PORT=3000
```

## Database Schema

The application uses Prisma ORM. Key models include:

- **User**: User accounts with authentication
- **Event**: Event listings
- **CartItem**: Shopping cart items
- **Order**: Order records

See `backend/prisma/schema.prisma` for the complete schema.

## Development

### Running in Development Mode

```bash
npm run dev
```

### Database Migrations

```bash
# Create a new migration
npx prisma migrate dev --name migration_name

# Apply migrations
npx prisma migrate deploy
```

### Prisma Studio (Database GUI)

```bash
npx prisma studio
```
