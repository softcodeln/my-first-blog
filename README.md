# My First Blog (Django)

A simple **blog application** built with **Django 2.0** while following the **[Django Girls Tutorial](https://tutorial.djangogirls.org/)**. It shows published blog posts from the database, and posts are managed through the Django admin.

---

## ✨ Features

- A `Post` model with an author, title, text, creation date and publication date
- A `publish()` method that sets the publication date to now
- A post list page that shows posts published up to now, oldest first
- **Django admin** for creating, editing and publishing posts
- Settings for deploying to **[PythonAnywhere](https://www.pythonanywhere.com/)**

---

## 📂 Project Structure

```
my-first-blog/
├── manage.py
├── mysite/                  # Project settings and the root URL config
│   ├── settings.py          # TIME_ZONE = 'Asia/Kolkata', STATIC_ROOT, ALLOWED_HOSTS
│   ├── urls.py
│   └── wsgi.py
├── blog/                    # Blog app
│   ├── models.py            # Post model
│   ├── views.py             # post_list view
│   ├── urls.py              # '' → post_list
│   ├── admin.py             # Registers Post with the admin
│   ├── migrations/
│   └── templates/blog/post_list.html
├── db.sqlite3               # SQLite development database
└── requirements.txt.txt     # Django~=2.0.6
```

### The model

```python
class Post(models.Model):
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    text = models.TextField()
    created_date = models.DateTimeField(default=timezone.now)
    published_date = models.DateTimeField(blank=True, null=True)

    def publish(self):
        self.published_date = timezone.now()
        self.save()
```

---

## 🚀 Running Locally

**Prerequisites:** Python 3.6 or later.

```bash
git clone https://github.com/softcodeln/my-first-blog.git
cd my-first-blog

# Create a virtual environment and install Django
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt.txt

# Set up the database and an admin user
python manage.py migrate
python manage.py createsuperuser

# Start the development server
python manage.py runserver
```

- Blog: http://127.0.0.1:8000/
- Admin: http://127.0.0.1:8000/admin/. Log in, add posts and set their publication date so they appear on the blog.

---

## 🌍 Deployment

`ALLOWED_HOSTS` already includes `.pythonanywhere.com`. To deploy, follow the [Django Girls deployment chapter](https://tutorial.djangogirls.org/en/deploy/).

---

## 📝 Notes

- This was a learning project, so `DEBUG = True` and the `SECRET_KEY` is committed in `settings.py`. A real deployment should read both from environment variables.
- The `myvenv/`, `ENV/` and `ENVS/` virtual-environment folders and `db.sqlite3` are committed. They would normally be listed in `.gitignore`.
- The requirements file is named `requirements.txt.txt`. Renaming it to `requirements.txt` lets hosting platforms find it automatically.

---

## 🙏 Acknowledgements

Built with the [Django Girls Tutorial](https://tutorial.djangogirls.org/).
