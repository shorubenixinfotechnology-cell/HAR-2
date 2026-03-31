# Human Activity Recognition (HAR) Project

A Django-based web application for Human Activity Recognition with user authentication, feedback system, and activity monitoring features.

## 🚀 Features

### Core Functionality
- **User Authentication**: Custom user system with email verification
- **Activity Recognition**: Real-time human activity detection and prediction
- **Feedback System**: Comprehensive feedback collection for system improvement
- **User Activity Tracking**: Monitor user interactions and system usage
- **Admin Panel**: Full administrative control over users and data

### Key Components
- **Custom User Model**: Enhanced authentication with email/username login
- **Activity Monitoring**: Track user activities, login/logout, profile updates
- **Feedback Collection**: Multi-type feedback system (Bug Reports, Feature Requests, General Feedback)
- **HAR-Specific Feedback**: Specialized feedback for activity recognition system evaluation
- **Email Verification**: Secure user registration with email confirmation

## 🛠️ Technology Stack

- **Backend**: Django 6.0.3
- **Database**: SQLite3 (development)
- **Frontend**: Bootstrap 5 with Crispy Forms
- **Authentication**: Custom user model with email verification
- **ML/AI**: TensorFlow, OpenCV, NumPy (for activity recognition)
- **Image Processing**: Pillow

## 📋 Requirements

- Python 3.8+
- Django 4.2.0+
- TensorFlow 2.10.0+
- OpenCV-Python 4.5.0+
- NumPy 1.21.0+
- Pillow 9.0.0+
- Python-decouple 3.6+
- Whitenoise 6.0.0+

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd har_project-1
```

### 2. Create Virtual Environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Database Setup
```bash
python manage.py migrate
```

### 5. Create Superuser
```bash
python manage.py createsuperuser
```

### 6. Run the Development Server
```bash
python manage.py runserver
```

## 🔧 Configuration

### Environment Variables
Create a `.env` file in the project root:
```
SECRET_KEY=your-secret-key-here
DEBUG=True
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
```

### Database Settings
- **Development**: SQLite3 (default)
- **Production**: Configure PostgreSQL/MySQL in settings.py

## 📱 Usage

### Access Points
- **Main Application**: `http://127.0.0.1:8000`
- **Admin Panel**: `http://127.0.0.1:8000/admin`
- **Login**: `http://127.0.0.1:8000/accounts/login`
- **Register**: `http://127.0.0.1:8000/accounts/register`

### Default Admin Credentials
- **Username**: `admin`
- **Password**: `admin`

## 🏗️ Project Structure

```
har_project/
├── har_project/          # Main Django project
│   ├── settings.py       # Project settings
│   ├── urls.py          # Main URL configuration
│   └── wsgi.py          # WSGI configuration
├── activity/            # Main app for activity recognition
│   ├── models.py        # Data models (UserActivity, Feedback, etc.)
│   ├── views.py         # View logic
│   ├── forms.py         # Form definitions
│   └── templates/       # HTML templates
├── accounts/            # User authentication app
│   ├── models.py        # Custom user model
│   ├── views.py         # Authentication views
│   └── forms.py         # Authentication forms
├── templates/           # Global templates
├── static/             # Static files (CSS, JS, images)
├── UCI HAR Dataset/     # Activity recognition dataset
└── db.sqlite3          # SQLite database (development)
```

## 📊 Models Overview

### UserActivity
Tracks user interactions with the system:
- Login/logout events
- Profile updates
- Password changes
- Custom activities

### HARFeedback
Specialized feedback for the HAR system:
- User experience ratings
- Technical feasibility assessments
- System architecture feedback
- Real-world performance expectations

### Feedback
General feedback system:
- Bug reports
- Feature requests
- General user feedback

## 🔐 Authentication Features

- **Custom User Model**: Email/username authentication
- **Email Verification**: Secure registration process
- **Password Recovery**: Forgot password functionality
- **Activity Logging**: Track user authentication events

## 📈 Activity Recognition

The system includes:
- **Real-time Prediction**: Live activity detection
- **Video Feed Processing**: Camera-based activity recognition
- **Confidence Scoring**: Prediction accuracy metrics
- **Data Storage**: Historical activity data

## 🔄 Development Workflow

### Making Changes
1. Modify models/views as needed
2. Run migrations: `python manage.py makemigrations`
3. Apply migrations: `python manage.py migrate`
4. Test changes: `python manage.py runserver`

### Adding Features
1. Create new models in `models.py`
2. Add corresponding views in `views.py`
3. Create templates in `templates/`
4. Update URL configuration

## 🐛 Troubleshooting

### Common Issues
- **TensorFlow Installation**: May require specific Python version
- **Virtual Environment**: Ensure activation before running commands
- **Database Migrations**: Run `python manage.py migrate` after model changes

### Port Conflicts
If port 8000 is occupied:
```bash
python manage.py runserver 8080
```

## 📝 API Endpoints

### Authentication
- `POST /accounts/login` - User login
- `POST /accounts/register` - User registration
- `GET /accounts/logout` - User logout

### Activity Recognition
- `GET /activity/predict` - Activity prediction interface
- `GET /activity/video_feed` - Video streaming endpoint

### Feedback
- `POST /activity/feedback` - Submit feedback
- `GET /activity/feedback_list` - View feedback history

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For issues and questions:
- Create an issue in the repository
- Use the in-app feedback system
- Contact the development team

## 🔮 Future Enhancements

- **Mobile App**: React Native mobile application
- **Real-time Notifications**: WebSocket-based alerts
- **Advanced Analytics**: Detailed activity insights
- **Multi-language Support**: Internationalization
- **Cloud Deployment**: Docker containerization

---

**Note**: This project uses the UCI HAR Dataset for activity recognition training and evaluation.
