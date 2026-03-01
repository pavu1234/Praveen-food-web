# Food Ordering Application

A full-stack food ordering web application with role-based access control and country-based restrictions.

## Tech Stack

### Frontend
- **React** with TypeScript
- **Wouter** for routing
- **TanStack Query** for data fetching
- **Zustand** for cart state management
- **Shadcn UI** for components
- **Tailwind CSS** for styling

### Backend
- **Express.js** for API server
- **PostgreSQL** (Neon) for database
- **Drizzle ORM** for database queries
- **JWT** for authentication

## Architecture

### Database Schema

The application uses the following models:

1. **Users** - Authentication and role management (Admin, Manager, Member)
2. **Restaurants** - Restaurant listings with country association
3. **Menu Items** - Food items linked to restaurants
4. **Orders** - User orders with status tracking
5. **Order Items** - Individual items within an order
6. **Payment Methods** - User payment information

### Role-Based Permissions

#### Admin
- Access to all data across all countries
- Can create orders, checkout, cancel orders
- Can update payment methods

#### Manager
- Restricted to their own country's data
- Can create orders, checkout, cancel orders
- Cannot update payment methods

#### Member
- Restricted to their own country's data
- Can only view restaurants/menu items and create orders
- Cannot checkout or cancel orders
- Cannot update payment methods

### Country-Based Restrictions

- Managers and Members can only access restaurants, orders, and data from their assigned country
- Admin has global access to all countries
- Example: Manager-India cannot view or modify America data

## API Endpoints

### Authentication
- `POST /api/auth/login` - Login with email/password
- `GET /api/auth/me` - Get current user info

### Restaurants
- `GET /api/restaurants` - List restaurants (filtered by country for non-admins)
- `GET /api/restaurants/:restaurantId/menu-items` - Get menu items for a restaurant

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders` - List orders (filtered by role/country)
- `POST /api/orders/:id/checkout` - Complete order payment
- `PATCH /api/orders/:id/cancel` - Cancel an order

### Payment Methods
- `GET /api/payment-methods` - List payment methods
- `POST /api/payment-methods` - Add payment method
- `PUT /api/payment-methods/:id` - Update payment method (Admin only)

## Seed Data

The application includes pre-seeded users for testing:

1. **Nick Fury** - `nick@fury.com` (Admin, Global access)
2. **Captain Marvel** - `carol@marvel.com` (Manager, India)
3. **Captain America** - `steve@rogers.com` (Manager, America)
4. **Thanos** - `thanos@titan.com` (Member, India)
5. **Thor** - `thor@asgard.com` (Member, India)
6. **Travis** - `travis@scott.com` (Member, America)

**Password for all users:** `password123`

## Features

- **JWT Authentication** - Token stored in localStorage
- **Shopping Cart** - Client-side cart with Zustand
- **Role-Based UI** - Buttons hidden based on user permissions
- **Country Filtering** - Data automatically filtered by country for non-admin users
- **Order Management** - Create, view, checkout, and cancel orders
- **Payment Methods** - Manage payment information (Admin only)

## Development

### Running the Application
```bash
npm run dev
```

### Database Management
```bash
npm run db:push  # Sync schema to database
```

## Project Structure

```
client/
  src/
    components/   # UI components and layouts
    hooks/        # Custom React hooks for data fetching
    pages/        # Page components
    store/        # Zustand state management
    lib/          # Utilities (auth, query client)

server/
  db.ts          # Database connection
  storage.ts     # Data access layer
  routes.ts      # API route handlers

shared/
  schema.ts      # Drizzle database schema
  routes.ts      # API contract definitions
```

## Security

- JWT tokens for authentication
- Role-based access control at API level
- Country-based data isolation
- Authorization middleware on all protected routes