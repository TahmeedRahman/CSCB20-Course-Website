# CSCB20 - Introduction to Databases & Web Apps

A Flask-based web application for the CSCB20 course at UofT. This site provides course materials, assignments, grades, and feedback management.

## Features

- User authentication (students and instructors)
- Course syllabus and lecture materials
- Assignment and lab management
- Student grade tracking with remark requests
- Anonymous feedback system
- Instructor feedback review interface

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd "B20 Website"
```

2. Create a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the Application

1. Activate the virtual environment:
```bash
source venv/bin/activate
```

2. Run the Flask app:
```bash
python3 app.py
```

3. Open your browser and navigate to:
```
http://localhost:5000
```

## Project Structure

```
.
├── app.py                 # Main Flask application
├── templates/             # HTML templates
├── static/
│   └── css/              # Stylesheets
├── instance/             # Instance-specific files (auto-generated)
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## Database

The application uses SQLite for data storage. The database is automatically created when the app runs.

### Models

- **Registered**: User accounts (students and instructors)
- **Feedback**: Anonymous feedback submissions
- **Marks**: Student assignment and exam grades

## Author

Designed by Tahmeed Rahman

## License

[Add your license here]
