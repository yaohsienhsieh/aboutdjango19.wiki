# code_list

sudo lsof -t -i tcp:8000 | xargs kill -9

python manage.py startapp posts

models.py -> # MVC MODEL VIEW CONTROLLER

```
class Post(models.Model):
	title = models.CharField(max_length=120)
	content = models.TextField()
	updated = models.DateTimeField(auto_now=True, auto_now_add=False)
	timestamp = models.DateTimeField(auto_now=False, auto_now_add=True)

	def _unicode_(self):
		return self.title

	def _str_(self):
		return self.title
```

settings.py

```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'posts',
]
```

python manage.py migrate

python manage.py makemigrations

python manage.py migrate

