If you are in early development cycle and don't care about your current database data you can just remove it and than migrate. But first you need to clean migrations dir

```
rm  your_app/migrations/*

rm db.sqlite3
python manage.py makemigrations
python manage.py migrate
```

admin.py

```