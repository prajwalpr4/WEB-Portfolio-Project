# PHP & MySQL Setup Guide

## Overview
Your contact form now saves data to a MySQL database using PHP backend. This guide will help you set up the database and configure the connection.

## Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- A local server (XAMPP, WAMP, or LAMP)

## Setup Steps

### 1. Start Your Local Server
- **XAMPP**: Start Apache and MySQL from the XAMPP Control Panel
- **WAMP**: Start WAMP from the system tray
- **LAMP**: Ensure Apache and MySQL services are running

### 2. Create the Database

#### Option A: Using phpMyAdmin (Easiest)
1. Open phpMyAdmin: `http://localhost/phpmyadmin`
2. Click "New" to create a new database
3. Enter database name: `portfolio_db`
4. Click "Create"
5. Select the `portfolio_db` database
6. Go to the "SQL" tab
7. Copy and paste the contents of `database.sql`
8. Click "Go" to execute

#### Option B: Using MySQL Command Line
```bash
mysql -u root -p
```
Then paste the contents of `database.sql` and press Enter.

### 3. Configure Database Credentials

Edit `config/database.php` and update these lines with your database credentials:

```php
define('DB_HOST', 'localhost');    // Usually localhost
define('DB_USER', 'root');         // Your MySQL username
define('DB_PASS', '');             // Your MySQL password (empty for default XAMPP)
define('DB_NAME', 'portfolio_db'); // Database name
```

### 4. Verify the Setup

1. Open your portfolio website in a browser
2. Navigate to the "Get In Touch" section
3. Fill out the contact form with test data
4. Click "Send Message"
5. You should see a success message

### 5. View Submitted Messages

#### Using phpMyAdmin:
1. Open phpMyAdmin: `http://localhost/phpmyadmin`
2. Select `portfolio_db` database
3. Click on `contact_messages` table
4. View all submitted messages

#### Using MySQL Command Line:
```bash
mysql -u root -p portfolio_db
SELECT * FROM contact_messages;
```

## Database Schema

The `contact_messages` table contains:
- `id`: Unique message identifier
- `name`: Sender's name
- `email`: Sender's email address
- `message`: Message content
- `created_at`: Timestamp when message was created
- `updated_at`: Timestamp when message was last updated

## Security Notes

- ✅ SQL injection protection: Using prepared statements
- ✅ Input validation: Server-side validation on all fields
- ⚠️ TODO: Add CSRF token protection for production
- ⚠️ TODO: Implement rate limiting to prevent spam
- ⚠️ TODO: Add email notification when new message arrives

## Troubleshooting

### "Database connection failed"
- Check if MySQL is running
- Verify credentials in `config/database.php`
- Ensure `portfolio_db` database exists

### "Table doesn't exist"
- Run the SQL script from `database.sql` again
- Check if you're using the correct database name

### Form submission fails silently
- Check browser console for errors (F12 → Console tab)
- Check PHP error logs in your server directory
- Ensure `api/save-message.php` file exists

### CORS errors
- The API already has CORS headers enabled
- If issues persist, check your server configuration

## Next Steps (Optional)

1. **Add email notifications**: Send email when new message arrives
2. **Create admin panel**: View and manage messages
3. **Add reCAPTCHA**: Prevent spam submissions
4. **Export messages**: Add CSV/PDF export functionality
5. **Message deletion**: Add ability to delete old messages

## Support

For issues or questions, refer to:
- PHP Documentation: https://www.php.net/manual/
- MySQL Documentation: https://dev.mysql.com/doc/
- XAMPP Documentation: https://www.apachefriends.org/
