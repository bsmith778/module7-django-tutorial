# Module 7 Tutorial - Forms, Data, and Security

This repository is for the Module 7 Django tutorial assignment. It follows the Django Girls tutorial sections for extending the application, Django forms, adding security, adding more website features, deployment/domain notes, and creating a comment model.

## What this project includes

- A simple Django blog application
- A `Post` model
- A `Comment` model
- Django forms using `ModelForm`
- Login-required security for creating, editing, deleting, publishing, and commenting
- Draft posts and published posts
- Basic templates and URLs
- Notes for Heroku deployment and domain setup

## Tutorial sections completed/read

- Extend Your Application
- Django Forms
- Homework - Adding Security to Your Website
- Domain
- Deploy to Heroku
- Homework: Add more to your website
- Homework: Create comment model

## How to run locally

```bash
python -m venv venv
source venv/bin/activate  # Mac
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open:

```text
http://127.0.0.1:8000/
```

## Security notes

This project uses Django's `login_required` decorator to protect pages that should only be available to logged-in users, such as creating posts, editing posts, deleting posts, publishing drafts, and approving comments.

## Deployment notes

For Heroku deployment, this project includes:

- `requirements.txt`
- `Procfile`
- `runtime.txt`

Before deploying, a real project should also configure environment variables and production settings.
