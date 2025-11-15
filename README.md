# Community Calendar - Social Network

A community-focused social network for building and managing monthly calendars together. Users can post events to a timeline (similar to Facebook), view events on an interactive calendar, and engage with the community through comments.

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![Flask](https://img.shields.io/badge/flask-3.0+-green.svg)
![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)

## Features

- 🔐 **User Authentication**: Complete registration, login, and profile management
- 👤 **Profile Management**: Upload profile images and customize display names
- 📱 **Timeline UI**: Facebook-style feed for posting and viewing events
- 📅 **Calendar View**: Interactive calendar powered by FullCalendar
- 💬 **Event Comments**: Engage with events through commenting
- 🔍 **Event Modals**: Click calendar events to view full details in a modal
- 👑 **Admin Panel**: User and event management dashboard
- 🔒 **Secure by Default**: CSRF protection, CSP headers, HTTPS enforcement

## Tech Stack

- **Backend**: Python Flask 3.0
- **Database**: Google Cloud Datastore (NDB)
- **Frontend**: Bootstrap 5, FullCalendar, Font Awesome
- **Platform**: Google App Engine (Python 3.11)
- **Security**: Flask-Talisman (CSP), Flask-SeaSurf (CSRF)

## Quick Start

### Prerequisites

- Python 3.11 or higher
- [Google Cloud SDK](https://cloud.google.com/sdk/install)
- Git

### Local Development

1. **Clone the repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/community-calendar.git
   cd community-calendar
   ```

2. **Create and activate virtual environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Start Cloud Datastore Emulator** (in a separate terminal):
   ```bash
   gcloud beta emulators datastore start --no-store-on-disk --consistency=1.0 --host-port=localhost:8081
   ```

5. **Set environment variables**:
   ```bash
   export DATASTORE_EMULATOR_HOST=localhost:8081
   export DATASTORE_PROJECT_ID=community-calendar-dev
   ```

6. **Run the application**:
   ```bash
   python main.py
   ```

   Or use the provided script (Unix/Mac):
   ```bash
   chmod +x run.sh
   ./run.sh
   ```

7. **Open your browser**: http://localhost:8080

### First Admin User

To create your first admin user, you have two options:

**Option 1**: Temporarily modify `main.py` in the register route:
```python
user = User(
    email=email,
    password_hash=User.hash_password(password),
    display_name=display_name,
    is_admin=True  # Add this line for first user only
)
```

**Option 2**: After registration, manually update in the datastore emulator or production console.

## Deployment to Google App Engine

### Setup

1. **Create GCP project**:
   ```bash
   gcloud projects create YOUR-PROJECT-ID
   gcloud config set project YOUR-PROJECT-ID
   ```

2. **Enable APIs**:
   ```bash
   gcloud services enable datastore.googleapis.com cloudbuild.googleapis.com
   ```

3. **Initialize App Engine**:
   ```bash
   gcloud app create --region=us-central
   ```

4. **Update security settings** in `settings.py` or `app.yaml`:
   ```python
   SECRET_KEY = "your-production-secret-key-here"
   ```

### Deploy

```bash
gcloud app deploy app.yaml
```

Visit: `https://YOUR-PROJECT-ID.appspot.com`

## Project Structure

```
community-calendar/
├── main.py                 # Flask app & routes
├── models.py               # Database models
├── settings.py             # Configuration
├── requirements.txt        # Dependencies
├── app.yaml               # App Engine config
├── run.sh                 # Dev server script
├── templates/             # HTML templates
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   ├── profile.html
│   ├── timeline.html
│   ├── event.html
│   ├── calendar.html
│   └── admin.html
└── static/
    ├── css/
    │   └── style.css
    ├── img/
    │   └── default-avatar.svg
    └── uploads/           # User uploads
```

## Usage

### For Users

1. **Register** at `/register`
2. **Post Events** on the timeline with title, description, date, time, location
3. **View Timeline** to see all community events
4. **View Calendar** for an interactive calendar view
5. **Comment** on events to engage with the community
6. **Update Profile** to customize your profile and upload an avatar

### For Admins

1. Access **Admin Panel** via the navbar
2. **Manage Users**: Promote/demote admin status
3. **Moderate Events**: View and delete any event
4. **View Stats**: Total users, events, and admins

## Key Routes

| Route | Description | Auth Required |
|-------|-------------|---------------|
| `/` or `/timeline` | Main event feed | ✅ |
| `/calendar` | Interactive calendar | ✅ |
| `/register` | User registration | ❌ |
| `/login` | User login | ❌ |
| `/logout` | User logout | ✅ |
| `/profile` | Profile management | ✅ |
| `/event/<id>` | Event details & comments | ✅ |
| `/admin` | Admin dashboard | ✅ (Admin) |
| `/api/events` | Events JSON (for calendar) | ✅ |
| `/api/event/<id>` | Event detail JSON | ✅ |

## Database Models

### User
- `email` - Unique email address
- `password_hash` - SHA-256 hashed password
- `display_name` - Public name
- `profile_image_url` - Avatar URL
- `is_admin` - Admin flag
- `created_at` - Registration timestamp

### Event
- `title` - Event title
- `description` - Event description
- `event_date` - Date (required)
- `event_time` - Time (optional)
- `location` - Location (optional)
- `author_key` - User reference
- `created_at` / `updated_at` - Timestamps

### Comment
- `content` - Comment text
- `author_key` - User reference
- `event_key` - Event reference
- `created_at` - Timestamp

## Security Features

✅ **CSRF Protection** - All forms protected
✅ **Content Security Policy** - Strict CSP headers
✅ **HTTPS Only** - All traffic encrypted
✅ **Secure Cookies** - HttpOnly, Secure, SameSite
✅ **Password Hashing** - SHA-256 hashing
✅ **Input Validation** - Form data validation
✅ **Role-based Access** - Admin route protection

## Customization

### Adding Admin Features

```python
@app.route('/admin/custom')
@admin_required
@ndb_context
def custom_admin_feature():
    # Your code
    return flask.render_template('custom.html')
```

### Custom Styling

Edit `static/css/style.css` to customize appearance.

### Cloud Storage for Images

For production, integrate Google Cloud Storage:

```python
from google.cloud import storage

def upload_to_gcs(file, filename):
    client = storage.Client()
    bucket = client.bucket('your-bucket')
    blob = bucket.blob(f'images/{filename}')
    blob.upload_from_file(file)
    return blob.public_url
```

## Troubleshooting

**Datastore connection errors**:
- Ensure emulator is running on port 8081
- Check environment variables are set

**CSP errors (resources not loading)**:
- Check `settings.py` CSP_POLICY
- Add CDN domains to appropriate directives

**Import errors**:
```bash
pip install --upgrade -r requirements.txt
```

**Port 8080 in use**:
```bash
lsof -ti:8080 | xargs kill -9
```

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

Apache License 2.0 - see [LICENSE](LICENSE) file

## Acknowledgments

- Built on [Google's Secure Scaffold](https://github.com/google/gae-secure-scaffold-python3)
- [Flask](https://flask.palletsprojects.com/)
- [FullCalendar](https://fullcalendar.io/)
- [Bootstrap](https://getbootstrap.com/)
