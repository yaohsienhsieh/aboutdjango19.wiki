If you are in early development cycle and don't care about your current database data you can just remove it and than migrate. But first you need to clean migrations dir

```
rm  your_app/migrations/*

rm db.sqlite3
python manage.py makemigrations
python manage.py migrate
```

admin.py

```
from django.contrib import admin

# Register your models here. Django administration page
from .models import Post

class PostModelAdmin(admin.ModelAdmin):
	list_display = ["title","timestamp","content","updated"]
	list_display_links = ["updated"]
	list_editable = ["title"]
	list_filter = ["updated","timestamp"]
	search_fields = ["title","content"]	

	class Meta:
		model = Post

admin.site.register(Post,PostModelAdmin)
```