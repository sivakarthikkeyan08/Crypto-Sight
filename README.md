# CryptoSight

CryptoSight is a web application for tracking and analyzing cryptocurrency data. It uses Django for the backend and Celery for running asynchronous background tasks.

See [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md) for a concise overview of the data pipeline, LSTM inference, evaluation, and Django/Celery/Redis architecture.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Python 3.12**
- **Redis**: Required as a message broker for Celery.
  - **macOS**: `brew install redis`
  - **Ubuntu/Debian**: `sudo apt-get install redis-server`
  - **Windows**: Download and install from the Redis on Windows releases page.
- **Git**

## Setup Instructions

Follow these steps to get your development environment set up.

### 1. Clone the Repository

```shell
git clone <your-repository-url>
cd cryptosight(w)
```

### 2. Create and Activate a Virtual Environment

It is highly recommended to use a virtual environment to manage project-specific dependencies.

```shell
# On Windows
python -m venv venv
.\venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

Navigate to the `CryptoSight` directory (where `requirements.txt` is located) and install the required packages.

```shell
cd CryptoSight
pip install -r requirements-dev.txt
```

### 4. Configure Environment Variables

This project uses a `.env` file to manage environment variables. In the `CryptoSight` directory, create a new file named `.env` and add the following configuration.

```env
# .env

# Django secret key. Use a long, random string.
#To create a secret key
#python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
SECRET_KEY="your-strong-secret-key-here"

# Set to True for development, False for production
DEBUG=True

# For local development with SQLite
DATABASE_URL="sqlite:///db.sqlite3"

# Redis URL for Celery
CELERY_BROKER_URL="redis://localhost:6379/0"
CELERY_RESULT_BACKEND="redis://localhost:6379/0"

# USD to INR conversion rate
USD_TO_INR="88.75"
```

### 5. Set Up the Database

Run the Django migrations to create the database schema.

```shell
python manage.py migrate
```

## Running the Application

To run the application, you need to start Redis, the Celery workers, and the Django development server. **It's best to run each command in a separate terminal window.**

### Terminal 1: Start Redis

If Redis is not already running in the background, start it.

```shell
# On macOS/Linux (if not running as a service)
redis-server

# On Windows
redis-server.exe
```

### Terminal 2: Start the Celery Worker

Make sure your virtual environment is activated and you are in the `CryptoSight` directory.

```shell
celery -A futurecoin_project worker -l info -P solo
```

### Terminal 3: Start the Celery Beat Scheduler

Celery Beat is responsible for scheduling periodic tasks.

```shell
celery -A futurecoin_project beat -l info --scheduler django_celery_beat.schedulers:DatabaseScheduler
```

### Terminal 4: Start the Django Server

Finally, run the Django development server.

```shell
python manage.py runserver
```

Your application will be available at **http://127.0.0.1:8000/**.