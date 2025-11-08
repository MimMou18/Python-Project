# Django Phone Authentication Example

This is a simple Django project that uses phone number authentication instead of username/email.

## How to Run
1. Create and activate a virtual environment.
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Apply migrations:
   ```
   python manage.py makemigrations
   python manage.py migrate
   ```
4. Run server:
   ```
   python manage.py runserver
   ```
5. Visit:
   - `http://127.0.0.1:8000/` → login page
   - `http://127.0.0.1:8000/register/` → registration page
