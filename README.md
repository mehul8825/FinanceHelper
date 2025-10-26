# FinanceHelper
This is helper for stock market analysis

$ uv venv
$ uv pip install Django django-tailwind
$ python -m ensurepip --upgrade
$ django-admin startproject backend

-> Add 'tailwind' to the INSTALLED_APPS list in your settings.py file.

$ python manage.py tailwind init

-> Add 'theme' to the INSTALLED_APPS list in your settings.py file.

-> add this under INSTALLED_APPS: 
TAILWIND_APP_NAME = 'theme'
INTERNAL_IPS = '127.0.0.1'

-> add this at the end of the settings.py:
NPM_BIN_PATH = 'E:\Nodejs\npm.cmd'

$ python .\manage.py startapp user

$ uv pip install djangorestframework

$ uv pip install djangorestframework-simplejwt

