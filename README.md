# Task: Deploy Blog-App with NginX as Reverse Proxy

## Objective

Set up and deploy a full-stack Blog application using NginX as a reverse proxy server with SSL/TLS encryption.

## Requirements

### 1. Project Setup

- Clone the [Blog-App](https://github.com/DevOpsByNavin/Blog-App) repository
- The application consists of:
  - A frontend (React/Vite)
  - Two backend services (`backend1` and `backend2`)
  - PostgreSQL database

### 2. Environment Setup

Install and configure the following technologies:

- PostgreSQL (database)
- Node.js (via NVM)
- NginX (reverse proxy)

### 3. Database Configuration

- Configure PostgreSQL to accept local connections
- Create a database and user for the application
- Set up proper permissions and schema ownership

### 4. Application Configuration

#### Frontend
- Configure environment variables
- Build the frontend for production
- Serve static files via NginX

#### Backend Services
- `backend1`: Handles user-related API operations (runs on port 3000)
- `backend2`: Manages blogs and comments API (runs on port 3001)
- Configure environment variables for both services
- Run database migrations

### 5. NginX Configuration

- Set up NginX as a reverse proxy
- Configure SSL/TLS using a self-signed certificate
- Redirect HTTP traffic to HTTPS
- Route API requests to appropriate backend services:
  - `/api/users` → backend1 (port 3000)
  - `/api/blogs` → backend2 (port 3001)
  - `/api/comments` → backend2 (port 3001)
- Serve frontend static files from `/var/www/blog-app`

### 6. SSL/TLS Setup

- Generate a self-signed SSL certificate using OpenSSL
- Configure NginX to use TLS 1.2 and TLS 1.3 protocols
- Secure certificate files with appropriate permissions

## Deliverables

1. A fully functional Blog application accessible via HTTPS
2. Documentation (README) explaining the setup process

## Additional Notes

- The application uses [Clerk](https://clerk.com) for authentication (API keys required)
- If running in a VM, use the VM's IP address; otherwise, use `localhost`
- Ensure all services are running before testing the application

