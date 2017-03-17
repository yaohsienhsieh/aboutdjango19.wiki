# code_list

sudo lsof -t -i tcp:8000 | xargs kill -9

python manage.py startapp posts

models.py -> # MVC MODEL VIEW CONTROLLER

```
class Post(models.Modle):
	title = models.CharField() # max_length=120)
	content = models.TextField()
	updatae = models.DateTimeField(auto_now=True, auto_now_add=False)
	timestamp = models.DateTimeField(auto_now=False, auto_now_add=True)

	def _unicode_(self):
		return self.title

	def _str_(self):
		return self.title
```

