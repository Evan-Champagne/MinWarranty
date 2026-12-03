# MinWarranty

MinWarranty is a web application that helps users organize and track their product warranties in one place. 
Users can register, log in, and manage their warranty information through a personal dashboard.

## Team Members

- Evan Champagne — 40326134
- Yu Par Aung — 40276673

## Tech Stack

**Frontend**
- HTML5
- CSS
- JavaScript

**Backend**
- Node.js
- Express.js

**Data Storage**
- JSON files

## Features

### Public Pages
- Public landing page accessible without an account
- Free warranty duration calculator
- Registration and login pages

### Accounts and Security
- User registration and login with hashed passwords using bcrypt
- Session-based authentication
- Protected dashboard access
- Per-user data isolation
- Server-side input validation
- CSRF protection
- Login rate limiting

### Warranty Dashboard
- Create, view, update, and delete warranties
- Track product warranty information
- Search and filter warranty records
- Manage warranty expiration dates
- Upload and manage receipt images

## Setup Instructions

### Prerequisites

- Node.js 20 or later
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/yofionayang/MinWarranty.git
cd MinWarranty
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root and add:

```env
SESSION_SECRET=replace_with_a_secure_random_secret
```

You can generate a secure secret using:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Copy the generated value into `SESSION_SECRET`.

Do not commit the `.env` file to GitHub.

## Run the Application

### Normal mode

```bash
npm start
```

### Development mode (automatic restart)

```bash
npm run dev
```

Open the application at:

http://localhost:3000

## How to Use

1. Open the MinWarranty website.
2. Register a new account.
3. Log in using your email and password.
4. Access your personal warranty dashboard.
5. Add a warranty and enter its details.
6. View, edit, search, or delete warranty records.
7. Log out when finished.

## Testing

The application was also tested manually for registration, login, logout, dashboard access, and warranty management features.

## Project Structure

```text
MinWarranty/
├── public/             # HTML, CSS, and frontend JavaScript
├── src/
│   ├── routes/         # Backend API routes
│   ├── validators/     # Input validation
│   ├── middleware/     # Authentication and security middleware
│   ├── services/       # Data storage and application services
│   ├── app.js          # Express application setup
│   └── server.js       # Server entry point
├── package.json        # Dependencies and npm scripts
├── package-lock.json   # Locked dependency versions
└── README.md           # Project documentation
```

## Notes

- User and warranty information is stored using JSON files.
- Authentication uses server-side sessions.
- Passwords are stored as hashes rather than plain text.
- Protected routes require authentication.
- Users should only be able to access their own warranty records.

## GitHub Repository

https://github.com/yofionayang/MinWarranty
