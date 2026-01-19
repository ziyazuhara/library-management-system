# Library Management System

A complete web-based Library Management System built with Python Flask, featuring user authentication, book management, and responsive design.

## Features

### For Students/Users:
- User registration and login
- Search books by title or author
- Issue books online
- View issued books with due dates
- Return books
- Responsive dashboard

### For Administrators:
- Admin login with special privileges
- Add new books to the library
- Delete books from inventory
- View library statistics
- Manage book availability

## Technology Stack

- **Backend**: Python Flask
- **Database**: SQLite
- **Frontend**: HTML5, CSS3, JavaScript
- **Authentication**: Session-based with password hashing
- **Design**: Responsive CSS Grid/Flexbox

## Project Structure

```
library_management/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── add_sample_data.py    # Script to add sample data
├── library.db            # SQLite database (created automatically)
├── templates/            # HTML templates
│   ├── base.html         # Base template
│   ├── home.html         # Home page
│   ├── login.html        # Login page
│   ├── register.html     # Registration page
│   ├── admin_dashboard.html  # Admin dashboard
│   ├── user_dashboard.html   # User dashboard
│   └── search.html       # Search page
└── static/              # Static files
    └── css/
        └── style.css     # Main stylesheet
```

## Database Schema

### Users Table
- id (Primary Key)
- username (Unique)
- password (Hashed)
- role (admin/user)
- created_at

### Books Table
- id (Primary Key)
- title
- author
- isbn (Unique)
- available_copies
- total_copies
- created_at

### Issued Books Table
- id (Primary Key)
- user_id (Foreign Key)
- book_id (Foreign Key)
- issue_date
- return_date
- returned (Boolean)

## Setup Instructions

### Prerequisites
- Python 3.7 or higher
- VS Code (recommended)

### Step 1: Clone/Download the Project
1. Download the project files to your desired location
2. Open VS Code
3. Open the `library_management` folder in VS Code

### Step 2: Set up Virtual Environment (Recommended)
```bash
# Open terminal in VS Code (Ctrl + `)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Initialize Database and Add Sample Data
```bash
# Run the main app once to create database
python app.py
# Stop the app (Ctrl + C) and then add sample data
python add_sample_data.py
```

### Step 5: Run the Application
```bash
python app.py
```

The application will be available at: `http://127.0.0.1:5000`

## Default Login Credentials

### Admin Account:
- **Username**: admin
- **Password**: admin123

### Sample User Accounts:
- **Username**: student1, **Password**: password123
- **Username**: student2, **Password**: password123
- **Username**: john_doe, **Password**: mypass

## Usage Guide

### For Students:
1. Register a new account or use sample credentials
2. Login to access the user dashboard
3. Browse available books
4. Click "Issue Book" to borrow a book
5. View your issued books in the dashboard
6. Return books when done

### For Administrators:
1. Login with admin credentials
2. View library statistics on the dashboard
3. Add new books using the form
4. Delete books by clicking the delete button
5. Monitor issued books and user activity

### Search Functionality:
- Use the search page to find books by title or author
- Search is available to all users
- Results show availability status

## Features Implemented

✅ User Authentication (Admin & Student)  
✅ Book Management (Add, Delete, View)  
✅ Book Issuing System  
✅ Book Return System  
✅ Search Functionality  
✅ Responsive Design  
✅ Session Management  
✅ Database Integration  
✅ Clean Project Structure  
✅ Sample Data  

## File Descriptions

- **app.py**: Main Flask application with all routes and database operations
- **templates/**: HTML templates using Jinja2 templating
- **static/css/style.css**: Responsive CSS with modern design
- **requirements.txt**: Python package dependencies
- **add_sample_data.py**: Script to populate database with test data

## Customization

### Adding New Features:
1. Add new routes in `app.py`
2. Create corresponding HTML templates
3. Update CSS for styling
4. Modify database schema if needed

### Styling Changes:
- Edit `static/css/style.css`
- Modify HTML templates in `templates/`
- Add JavaScript files in `static/js/` if needed

## Troubleshooting

### Common Issues:

1. **Module not found error**:
   - Ensure virtual environment is activated
   - Run `pip install -r requirements.txt`

2. **Database errors**:
   - Delete `library.db` and restart the application
   - Run `python add_sample_data.py` again

3. **Port already in use**:
   - Change the port in `app.py`: `app.run(debug=True, port=5001)`

4. **Template not found**:
   - Ensure all template files are in the `templates/` folder
   - Check file names match the routes

## Future Enhancements

- Email notifications for due dates
- Book reservation system
- Fine calculation for overdue books
- Advanced search filters
- Book categories and ratings
- User profile management
- Export functionality for reports

## License

This project is created for educational purposes and is free to use and modify.

## Contact

For questions or issues, please refer to the code comments or create an issue in the project repository.