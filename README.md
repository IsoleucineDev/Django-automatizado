# Django — Guia Rapida (Linux + MariaDB)

## 0. Ambiente Virtual
```bash
sudo apt install python3-venv python3-pip -y
python3 -m venv venv && source venv/bin/activate
pip install django mysqlclient pillow
```

## 1. Proyecto + Base de Datos
```bash
sudo mysql -u root -p
```
```sql
CREATE DATABASE midb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'miuser'@'localhost' IDENTIFIED BY 'mipass';
GRANT ALL PRIVILEGES ON midb.* TO 'miuser'@'localhost';
FLUSH PRIVILEGES; EXIT;
```
```bash
django-admin startproject miproyecto && cd miproyecto
```
`miproyecto/settings.py` — `DATABASES`:
```python
DATABASES = {'default': {'ENGINE': 'django.db.backends.mysql',
    'NAME': 'midb', 'USER': 'miuser', 'PASSWORD': 'mipass',
    'HOST': 'localhost', 'PORT': '3306'}}
```

## 2. App + Settings
```bash
python manage.py startapp miapp
```
`settings.py` → `INSTALLED_APPS`: agregar `'miapp'`

`miapp/models.py`:
```python
from django.db import models

class Producto(models.Model):
    nombre = models.CharField(max_length=100)
    precio = models.DecimalField(max_digits=8, decimal_places=2)
    def __str__(self): return self.nombre
```

## 3. Estructura
```
miproyecto/
├── manage.py
├── miproyecto/
│   ├── settings.py   ← INSTALLED_APPS, DATABASES
│   └── urls.py       ← rutas principales
└── miapp/
    ├── models.py     ← tablas
    ├── views.py      ← logica
    ├── urls.py       ← rutas app (crear)
    ├── forms.py      ← formularios (crear)
    └── templates/miapp/  ← HTML
```

## 4. Probar Cambios
```bash
python manage.py makemigrations && python manage.py migrate
python manage.py runserver   # http://127.0.0.1:8000
```

## 5. URL → Listar Entidades

`miapp/views.py`:
```python
from django.shortcuts import render
from .models import Producto

def lista(request):
    return render(request, 'miapp/lista.html', {'items': Producto.objects.all()})
```
`miapp/urls.py` (crear):
```python
from django.urls import path
from . import views
urlpatterns = [path('', views.lista, name='lista')]
```
`miproyecto/urls.py`:
```python
from django.urls import path, include
urlpatterns = [path('productos/', include('miapp.urls'))]
```
`miapp/templates/miapp/lista.html`:
```html
<!DOCTYPE html><html><body>
<h1>Productos</h1>
<ul>{% for i in items %}<li>{{ i }}</li>{% endfor %}</ul>
<a href="{% url 'nuevo' %}">+ Nuevo</a>
</body></html>
```

## 6. URL → Nueva Entidad

`miapp/forms.py` (crear):
```python
from django import forms
from .models import Producto
class ProductoForm(forms.ModelForm):
    class Meta:
        model = Producto
        fields = '__all__'
```
`miapp/views.py` — agregar:
```python
from django.shortcuts import redirect
from .forms import ProductoForm

def nuevo(request):
    form = ProductoForm(request.POST or None)
    if form.is_valid():
        form.save(); return redirect('lista')
    return render(request, 'miapp/form.html', {'form': form})
```
`miapp/urls.py` — agregar:
```python
path('nuevo/', views.nuevo, name='nuevo'),
```
`miapp/templates/miapp/form.html`:
```html
<!DOCTYPE html><html><body>
<h1>Nuevo Producto</h1>
<form method="post">{% csrf_token %}{{ form.as_p }}
<button type="submit">Guardar</button></form>
</body></html>
```
