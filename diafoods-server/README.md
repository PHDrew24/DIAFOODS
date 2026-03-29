# DIAFOODS Server

The backend of this application is built using Django, providing a robust and scalable server-side framework for handling APIs, database operations, and application logic.

## Customize configuration

See the official [Django Settings Reference](https://docs.djangoproject.com/en/stable/ref/settings/) for configuring your backend environment.


### Project Setup

```sh
# Install correct Python version
uv python install

# Sync environment
uv sync
```

### Run Django Development Server

```sh
# Start the development server
python manage.py runserver

# Run on a specific port
python manage.py runserver 8001
```

### Apply Database Migrations

```sh
# Apply migrations to the database
python manage.py migrate

# Create new migration files
python manage.py makemigrations
```

### Create Admin User

```sh
# Create a superuser for admin access
python manage.py createsuperusers
```

### Run Django Tests

```sh
# Run Black Formatter
black .
```

### Run Django Tests

```sh
# Run all tests
python manage.py test

# Run tests for a specific app
python manage.py test app_name

# Run tests from a specific file
python manage.py test app_name.tests

# Run a specific test class
python manage.py test app_name.tests.TestClassName

# Run a specific test method
python manage.py test app_name.tests.TestClassName.test_method_name
```

### Run Tests with Pytest (Recommended)

```sh
# Install pytest and Django support
pip install pytest pytest-django

# Run all tests
pytest

# Run tests with coverage
pip install pytest-cov
pytest --cov
```

### Other useful Django Commands

```sh
# Open Django shell
python manage.py shell

# Collect static files
python manage.py collectstatic

# Check project for issues
python manage.py check

# Open database shell
python manage.py dbshell
```
