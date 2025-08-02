cd C:\Users\Asus\Downloads\django_blog_project
2. Install Django
bash
Copy
Edit
pip install django
3. Make Migrations for the Blog App
bash
Copy
Edit
python manage.py makemigrations blog
4. Apply All Migrations
bash
Copy
Edit
python manage.py migrate
5. Create Superuser (Admin)
bash
Copy
Edit
python manage.py createsuperuser

python manage.py runserver



//7. Open in Browser
Blog Home: http://127.0.0.1:8000/

Admin Panel: http://127.0.0.1:8000/admin/ (login with your superuser)