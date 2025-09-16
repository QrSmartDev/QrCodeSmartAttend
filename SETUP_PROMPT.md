# Smart Attendance System - Complete Setup Guide

## Project Overview

Create a secure, multi-lecturer Smart Attendance System for educational departments. This Flask-based web application enables QR code scanning for student attendance tracking, with complete data isolation between different courses and lecturers.

## Core Features

- **Multi-Lecturer Authentication**: Secure registration and login system for multiple lecturers
- **Course-Based Data Isolation**: Each lecturer manages only their own students and attendance records  
- **QR Code Scanner**: Camera-based attendance marking with manual input fallback
- **Student Management**: Add, edit, delete students individually or via Excel bulk upload
- **Attendance Analytics**: Dashboard with statistics, trends, and export capabilities
- **Export Functions**: CSV and Excel reports with lecturer-specific data
- **Responsive UI**: Bootstrap-powered interface with dark theme support

## Required Dependencies

The system requires these Python packages (install automatically):
- flask, flask-login, flask-sqlalchemy
- pandas, openpyxl (for Excel functionality)
- werkzeug (secure password hashing)
- psycopg2-binary (database support)
- gunicorn (production deployment)

## Database Architecture

**Lecturers Table**: Stores course titles, emails, and hashed passwords
**Students Table**: Registration numbers and names (linked to lecturers via foreign key)
**Attendance Table**: Date/time records with lecturer isolation

## Security Features

- Password hashing with Werkzeug security
- Session management with Flask-Login
- All sensitive routes protected with @login_required decorators
- Complete data separation between lecturers
- No cross-lecturer data access possible

## Development Setup Instructions

1. **Initialize Flask App**: Create main.py with Flask application structure
2. **Database Setup**: SQLite with automatic table creation and sample data
3. **Authentication System**: Implement Flask-Login with secure password handling
4. **Frontend Templates**: Bootstrap-based responsive UI with QR scanner integration
5. **API Endpoints**: RESTful routes for attendance, student management, and exports
6. **Workflow Configuration**: Set Flask app to run on port 5000 with proper host binding

## Production Deployment

- Configure gunicorn for production deployment
- Use environment variables for sensitive configuration
- Enable proper session timeout and security headers
- Set up automated attendance cleanup (older than 6 months)

## User Experience Features

- Auto-dismissing success notifications (5 seconds)
- Real-time QR code scanning with camera selection
- Manual registration number input fallback
- Bulk student import via Excel templates
- Interactive dashboard with attendance analytics

## QR Scanner Integration

- Html5-QrCode library for camera access
- Automatic camera detection with mobile-optimized settings
- Support for multiple camera sources (front/back)
- Real-time feedback and success animations
- Error handling for camera permission issues

## File Structure

```
main.py                 # Flask application with all routes and logic
templates/
├── base.html          # Base template with Bootstrap and navigation
├── login.html         # Authentication interface
├── register.html      # New lecturer registration
├── scanner.html       # QR code scanning interface
├── admin.html         # Dashboard with analytics
└── manage_students.html # Student management interface
attendance.db          # SQLite database (auto-created)
```

## Key Implementation Notes

- **Host Configuration**: Bind Flask development server to 0.0.0.0:5000 for Replit proxy compatibility
- **Session Security**: Generate secure secret keys and implement session timeouts
- **Data Validation**: Input sanitization and proper error handling throughout
- **Mobile Optimization**: QR scanner optimized for mobile device cameras
- **Export Features**: Template downloads and data export with proper formatting

## Testing Checklist

- [ ] Lecturer registration and login flow
- [ ] Student management (add, edit, delete, bulk upload)
- [ ] QR scanner functionality across different devices
- [ ] Attendance marking and duplicate prevention
- [ ] Dashboard analytics and statistics display
- [ ] CSV/Excel export functionality
- [ ] Data isolation between different lecturers
- [ ] Session timeout and security features

## Browser Compatibility

Tested on modern browsers with camera access support. QR scanner requires HTTPS in production for camera permissions.

## Support & Troubleshooting

Common issues and solutions:
- **Camera not working**: Ensure HTTPS and camera permissions
- **Session timeout**: Re-login if attendance marking fails
- **Excel upload errors**: Use provided template format
- **Data isolation**: Each lecturer sees only their own course data

This system provides a complete, secure solution for department-wide attendance tracking with modern QR code technology and comprehensive administrative features.