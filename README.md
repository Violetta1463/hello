py -m venv venv
venv\Scripts\activate.bat
pip install django==5.0.7
mkdir hello && cd hello
django-admin startproject hello .
python manage.py runserver
