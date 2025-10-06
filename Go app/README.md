# Go + HTMX Authentication App

A simple web application demonstrating secure authentication and dynamic UI updates using Go and HTMX.

## Features

- 🔐 Cookie-based session authentication
- 🔒 Bcrypt password hashing
- 🚀 Dynamic UI updates with HTMX (no custom JavaScript)
- 📱 Responsive design with PicoCSS
- 🗄️ SQLite database with GORM
- ✨ Inline form validation and error handling

## Prerequisites

- Go 1.21 or higher
- No additional dependencies required (Go modules will handle everything)

## How to Run

1. **Install dependencies and run:**
   ```bash
   go mod tidy && go run .
   ```

2. **Access the application:**
   - Open your browser to: http://localhost:8082
   - Login with seeded credentials: `admin@example.com` / `Passw0rd!`

## Architecture

### Routes
- `GET /` - Home page (login or dashboard based on auth status)
- `POST /login` - Authenticate user and return dashboard partial
- `POST /logout` - Destroy session and return login partial  
- `GET /items` - Get user's items list (authenticated)
- `POST /items` - Create new item and return updated list (authenticated)

### Templates
- `base.html` - Main layout with `#app` container for HTMX swaps
- `login.html` - Login form partial
- `dashboard.html` - Dashboard with add item form and items container
- `items.html` - Items list partial for dynamic updates

### Database Schema
```sql
-- Users table
users: id (pk), email (unique), password_hash, created_at

-- Items table  
items: id (pk), user_id (fk), name, created_at
```

### Security Features
- Passwords hashed with bcrypt
- Session cookies marked `HttpOnly` and `SameSite=Lax`
- Template XSS protection via `html/template`
- Server-side session validation on protected routes

## HTMX Behavior

- **Login**: Form submits via HTMX, swaps `#app` content on success/failure
- **Logout**: Button triggers HTMX POST, swaps back to login view
- **Add Item**: Form submits and updates only the `#item-list` section
- **Load Items**: Items list lazy-loads via `hx-get` on dashboard load
- **Error Handling**: All errors return HTML fragments for inline display

## File Structure

```
├── main.go              # Main application with handlers
├── go.mod              # Go module dependencies
├── templates/          # HTML templates
│   ├── base.html       # Base layout
│   ├── login.html      # Login form partial
│   ├── dashboard.html  # Dashboard partial
│   └── items.html      # Items list partial
├── app.db              # SQLite database (created on first run)
└── README.md           # This file
```

## Demo Flow

1. Visit `/` → Shows login form
2. Enter wrong credentials → Inline error appears, email preserved
3. Enter correct credentials → Dashboard loads without page refresh
4. Add item with empty name → Inline error in items section
5. Add valid item → Items list updates in place
6. Click logout → Returns to login view inline
7. Try accessing `/items` without auth → Returns 401 HTML fragment

## Development Notes

- No custom JavaScript used (only HTMX script include)
- All dynamic updates handled by HTMX returning HTML partials
- Database auto-migrates on startup
- Admin user seeded automatically if not present
- Session expires after 7 days
- Responsive design works on mobile and desktop