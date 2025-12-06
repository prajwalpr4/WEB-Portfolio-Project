# 5. System Design

## Architecture Diagram (Frontend, Backend, Database)

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT SIDE (BROWSER)                      │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                     FRONTEND LAYER                           │  │
│  │  ┌────────────────┐  ┌────────────────┐  ┌──────────────┐   │  │
│  │  │   HTML5        │  │   CSS3         │  │ JavaScript   │   │  │
│  │  │  - Structure   │  │ - Styling      │  │ (ES6+)       │   │  │
│  │  │  - Semantic    │  │ - Animations   │  │ - Validation │   │  │
│  │  │    Markup      │  │ - Responsive   │  │ - DOM Manip. │   │  │
│  │  │  - Forms       │  │ - Dark/Light   │  │ - Fetch API  │   │  │
│  │  │  - Navigation  │  │   Mode         │  │ - Events     │   │  │
│  │  └────────────────┘  └────────────────┘  └──────────────┘   │  │
│  │                                                               │  │
│  │  Components:                                                 │  │
│  │  • Navigation Bar (with theme toggle)                        │  │
│  │  • Hero Section (profile intro)                              │  │
│  │  • About Section                                             │  │
│  │  • Skills Section                                            │  │
│  │  • Projects Section                                          │  │
│  │  • Achievements Section                                      │  │
│  │  • Contact Form (with validation)                            │  │
│  │  • Footer                                                    │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                    HTTP/HTTPS (JSON)
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         SERVER SIDE (XAMPP)                         │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                    BACKEND LAYER (PHP)                       │  │
│  │                                                               │  │
│  │  ┌────────────────────────────────────────────────────────┐  │  │
│  │  │  api/save-message.php                                 │  │  │
│  │  │  ├─ Receive JSON data from frontend                   │  │  │
│  │  │  ├─ Validate form data (server-side)                  │  │  │
│  │  │  ├─ Sanitize input (prevent SQL injection)            │  │  │
│  │  │  ├─ Process business logic                            │  │  │
│  │  │  ├─ Insert data into database                         │  │  │
│  │  │  └─ Return JSON response                              │  │  │
│  │  └────────────────────────────────────────────────────────┘  │  │
│  │                                                               │  │
│  │  ┌────────────────────────────────────────────────────────┐  │  │
│  │  │  config/database.php                                  │  │  │
│  │  │  ├─ Database connection settings                       │  │  │
│  │  │  ├─ Host, Username, Password                           │  │  │
│  │  │  ├─ Database name                                      │  │  │
│  │  │  └─ Connection pooling                                 │  │  │
│  │  └────────────────────────────────────────────────────────┘  │  │
│  │                                                               │  │
│  │  PHP Version: 7.4+                                           │  │
│  │  Server: Apache (via XAMPP)                                  │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                         SQL Queries
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      DATABASE LAYER (MySQL)                         │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              contact_messages Table                          │  │
│  │  ┌────────────────────────────────────────────────────────┐  │  │
│  │  │ Column Name    │ Data Type      │ Constraints         │  │  │
│  │  ├────────────────┼────────────────┼─────────────────────┤  │  │
│  │  │ id             │ INT            │ PRIMARY KEY, AUTO   │  │  │
│  │  │ name           │ VARCHAR(100)   │ NOT NULL            │  │  │
│  │  │ email          │ VARCHAR(100)   │ NOT NULL            │  │  │
│  │  │ message        │ TEXT           │ NOT NULL            │  │  │
│  │  │ created_at     │ TIMESTAMP      │ DEFAULT CURRENT     │  │  │
│  │  │ status         │ VARCHAR(20)    │ DEFAULT 'unread'    │  │  │
│  │  │ ip_address     │ VARCHAR(45)    │ NULLABLE            │  │  │
│  │  └────────────────────────────────────────────────────────┘  │  │
│  │                                                               │  │
│  │  Database: portfolio_db                                       │  │
│  │  Engine: InnoDB                                               │  │
│  │  Charset: utf8mb4                                             │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## ER Diagram (Entity-Relationship Diagram)

```
┌──────────────────────────────────────────┐
│         contact_messages                 │
├──────────────────────────────────────────┤
│ PK │ id (INT)                            │
├────┼──────────────────────────────────────┤
│    │ name (VARCHAR(100)) NOT NULL        │
│    │ email (VARCHAR(100)) NOT NULL       │
│    │ message (TEXT) NOT NULL             │
│    │ created_at (TIMESTAMP)              │
│    │ status (VARCHAR(20))                │
│    │ ip_address (VARCHAR(45))            │
└──────────────────────────────────────────┘
         │
         │ One-to-Many
         │ (Future: Can extend to users table)
         │
         ▼
┌──────────────────────────────────────────┐
│         users (Future)                   │
├──────────────────────────────────────────┤
│ PK │ id (INT)                            │
├────┼──────────────────────────────────────┤
│    │ username (VARCHAR(50))              │
│    │ email (VARCHAR(100))                │
│    │ password (VARCHAR(255))             │
│    │ created_at (TIMESTAMP)              │
└──────────────────────────────────────────┘

Relationships:
- contact_messages stores all visitor inquiries
- Future: Can link messages to user accounts for admin panel
- Indexes on: id (PK), email (for quick lookups), created_at (for sorting)
```

---

## Data Flow Diagram

```
┌─────────────────────┐
│  User fills form    │
│  in browser         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Client-side Validation (JavaScript)    │
│  • Check required fields                │
│  • Validate email format                │
│  • Check message length                 │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Send JSON via fetch() to backend       │
│  POST /api/save-message.php             │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  PHP Backend Processing                 │
│  • Receive JSON data                    │
│  • Server-side validation               │
│  • Sanitize input (htmlspecialchars)    │
│  • Prepare SQL query                    │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Database Operation                     │
│  INSERT INTO contact_messages           │
│  (name, email, message, created_at)     │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Return JSON Response                   │
│  {success: true, message: "..."}        │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Frontend Handles Response              │
│  • Show success/error message           │
│  • Reset form fields                    │
│  • Update UI feedback                   │
└─────────────────────────────────────────┘
```

---

## System Components

### Frontend Components
- **Navigation Bar**: Sticky navigation with theme toggle and mobile hamburger menu
- **Hero Section**: Profile introduction with CTA buttons and social links
- **About Section**: Personal biography and background information
- **Skills Section**: Categorized skills (Languages, Frameworks, Styling, Tools)
- **Projects Section**: Featured projects with descriptions and tech stacks
- **Achievements Section**: Hackathon wins and recognitions
- **Contact Form**: Input validation, error handling, success feedback
- **Footer**: Social links and copyright information
- **Theme Toggle**: Dark/Light mode switcher with localStorage persistence

### Backend Components
- **API Endpoint** (`api/save-message.php`): Handles form submissions
- **Database Config** (`config/database.php`): Connection management
- **Validation Layer**: Server-side input validation and sanitization
- **Error Handling**: Comprehensive error messages and logging

### Database Components
- **contact_messages Table**: Stores all form submissions
- **Indexes**: On id, email, and created_at for performance
- **Constraints**: NOT NULL on required fields, AUTO_INCREMENT on id

---

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | HTML5 | Semantic markup and structure |
| | CSS3 | Styling, animations, responsive design |
| | JavaScript (ES6+) | Interactivity, validation, DOM manipulation |
| **Backend** | PHP 7.4+ | Server-side processing and business logic |
| **Database** | MySQL | Data persistence and retrieval |
| **Server** | Apache (XAMPP) | Web server hosting |
| **Icons** | Font Awesome | Icon library |
| **Fonts** | Google Fonts (Inter) | Typography |

---

## Security Considerations

- **Input Validation**: Both client-side (JavaScript) and server-side (PHP)
- **SQL Injection Prevention**: Using prepared statements or parameterized queries
- **XSS Prevention**: HTML escaping and sanitization (htmlspecialchars)
- **CORS**: Configured for same-origin requests
- **Error Handling**: Generic error messages to users, detailed logs on server
- **Data Sanitization**: Trimming whitespace, removing special characters
- **Rate Limiting**: Can be implemented to prevent spam submissions
