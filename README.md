# Week 13 Web Guestbook

A Django guestbook where visitors leave a name and a message. Built for PC15 Python Programming 2 w/ Lab, Week 13: Django Views & Form Handling.

## Features

- ModelForm (`EntryForm`) tied to the `Entry` model
- CSRF protection with `{% csrf_token %}`
- Server-side validation: `form.is_valid()` runs before `form.save()`
- Extra rule: a message must be at least 5 characters
- Blank or invalid submissions show error messages instead of saving
- Latest 3 messages on the page, with a View all messages popup
- Emerald, cream, and gold design

## Built with

- Python
- Django 6.1.4
- SQLite

## How to run

1. Clone or download this repository.
2. Create and activate a virtual environment:

```
python -m venv venv
venv\Scripts\activate
```

3. Install Django:

```
pip install django
```

4. Set up the database and start the server:

```
python manage.py migrate
python manage.py runserver
```

5. Open http://127.0.0.1:8000/ in your browser.

## Project structure

```
guestbook/
    templates/guestbook.html
    forms.py
    models.py
    views.py
    urls.py
guestbook_project/
    settings.py
    urls.py
manage.py
db.sqlite3
```

## Author
Ashley Nicole Belamide, 3.8 BSIT
