Welcome to the Django Polls Exercise wiki!

The Polls Django application is a basic implementation to use this framework.

It is based on tutorial named djangotutorial located [here](https://media.readthedocs.org/pdf/djangotutorial/1.8/djangotutorial.pdf)

Screenshots
<br>
Login
<br>
![Login]( https://github.com/EnriqueAldana/DjangoPolls_Exercise/blob/master/Images/Login.png)
<br>
Administration Home
<br>
![Administration Home](https://github.com/EnriqueAldana/DjangoPolls_Exercise/blob/master/Images/Administration_Home.png)
<br>
Questions List
<br>
![QuestionsList](https://github.com/EnriqueAldana/DjangoPolls_Exercise/blob/master/Images/Questions.png)
<br>
Adding question
<br>
![AddingQuestion](https://github.com/EnriqueAldana/DjangoPolls_Exercise/blob/master/Images/Adding%20question.png)
<br>
Validating question
<br>
![Validating question](https://github.com/EnriqueAldana/DjangoPolls_Exercise/blob/master/Images/Adding_Validation_Question.png)
<br>
### Spanish notes 

Django quick start

Supuestos:
Python 2.7 instalado 

Validado la instalacion de Django.
1.- Teclear python
teclear import django
teclear print(django.get_version())

Instalar Django
pip install Django==1.8
Instalar el controlador de acceso a la BD MySQL
pip install mysqlclient

Validar de nuevo
Teclear python -c "import django; print(django.get_version())"


Crear la primer Proyecto (Coleccion de aplicaciones que dan solucion a un requerimiento) y su primer App (Coleccion de librerias que implementan una funcionalidad)
1.- Situarce en un folder llamado apps por ejemplo homegroup:apps JEAS$ 
Teclear django-admin startproject polls

Editar la configuracion parea agregar la nueva app
Editamos de nuevo el archivo polls/settings.py
Agregar     
    ‘polls’,
en la variable INSTALLED_APPS al final
Debera quedar asi:

INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'polls',
)



Ejecutar este comando para crear las tablas de la BD
python manage.py migrate
Salida:
homegroup:polls JEAS$ python manage.py migrate
Operations to perform:
  Synchronize unmigrated apps: staticfiles, polls, messages
  Apply all migrations: admin, contenttypes, auth, sessions
Synchronizing apps without migrations:
  Creating tables...
    Running deferred SQL...
  Installing custom SQL...
Running migrations:
  Rendering model states... DONE
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying sessions.0001_initial... OK


Ejecutando la aplicacion
python manage.py runserver 8080


Ahora hay que hacer los Modelos en models.py

Luego ejecutar el comando para crear las tablas.
python manage.py makemigrations polls
python manage.py migrate

Sobre los modelos y Migraciones
Las migraciones son muy poderosas y nos permiten cambiar nuestros modelos a lo largo del tiempo, mientras se avanza con el proyecto, sin necesidad de borrar la base de datos o las tablas, y crear nuevas - se especializa en actualizar la base de datos sin perder información. Las veremos en más detalle en una parte más adelante del tutorial, pero por ahora, recordermos los 3 pasos para hacer cambios a nuestros modelos:
Cambiar nuestros modelos (en models.py).
Correr python manage.py makemigrations para crear las migraciones correspondientes a esos cam-
bios
Correrpython manage.py migrateparaaplicaresoscambiosalabasededatos.
La razón por la que hay comandos separados para crear y aplicar migraciones es porque vas a necesitar hacer commit de las migraciones en tu sistema de control de versiones y distribuirlas con tu app; no solamente hacen tu desarrollo más simple, también son reusables por otros desarrolladores y en producción.
Para tener la información completa de qué puede hacer la utilidad manage.py, podés leer la documentación de django-admin.py.



CREAR Un Superusuario para nuestra administracion
python manage.py createsuperuser

Usuario Admin
Password Admin
Correo Admin@admin.com


Correr el servidor
python manage.py runserver
Acceder a la administrracion
http://localhost:8000/admin/