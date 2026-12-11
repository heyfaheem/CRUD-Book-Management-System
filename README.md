# CRUD-Book-Management-System
# Exercise: Django MVT – CRUD Operations

**Title:** Book Management System

**Aim:** To develop a simple Book Management System using Django MVT architecture and perform CRUD operations using Django ORM.

**Problem Statement:**

Create a Django web application to manage book details. The application should allow users to add, view, update, and delete book records.

**Model Details:**

Create a `Book` model with the following fields:

1. `title` – CharField
2. `author` – CharField
3. `price` – IntegerField

**Tasks to Perform:**

1. Create a Django project and an application.
2. Define the `Book` model and perform database migrations.
3. Implement the Create operation to add new book details.
4. Implement the Read operation to display all books.
5. Implement the Update operation to modify a book's price.
6. Implement the Delete operation to remove a book record.
7. Configure URL routing and create the required HTML templates.
8. Test all CRUD operations in the browser.
9. ##code
10. ~~~
11. import sys
from django.conf import settings

settings.configure(
    DEBUG=True,
    SECRET_KEY='abc123',
    ROOT_URLCONF=__name__,
    ALLOWED_HOSTS=['*'],
    DATABASES={'default': {'ENGINE': 'django.db.backends.sqlite3', 'NAME': 'students.db'}},
    INSTALLED_APPS=['django.contrib.contenttypes'],
    MIDDLEWARE=['django.middleware.csrf.CsrfViewMiddleware'],
    TEMPLATES=[{'BACKEND': 'django.template.backends.django.DjangoTemplates'}],
)

import django
django.setup()

from django.db import models, connection
from django.shortcuts import redirect
from django.http import HttpResponse
from django.urls import path
from django.template import engines


# ---------- DATABASE TABLE ----------
class Student(models.Model):
    name = models.CharField(max_length=100)
    register_no = models.CharField(max_length=20)
    department = models.CharField(max_length=50)

    class Meta:
        app_label = 'students'


if Student._meta.db_table not in connection.introspection.table_names():
    with connection.schema_editor() as editor:
        editor.create_model(Student)


# ---------- HTML PAGES ----------
LIST_PAGE = """
<h1>Student Records</h1>
<h3>Add Student</h3>
<form method="post" action="/add/">
  {% csrf_token %}
  Name: <input name="name" required>
  Register No: <input name="register_no" required>
  Department: <input name="department" required>
  <button type="submit">Add</button>
</form>
<h3>All Students</h3>
<table border="1" cellpadding="8">
  <tr><th>Name</th><th>Register No</th><th>Department</th><th>Action</th></tr>
  {% for s in students %}
  <tr>
    <td>{{ s.name }}</td><td>{{ s.register_no }}</td><td>{{ s.department }}</td>
    <td><a href="/edit/{{ s.id }}/">Edit</a> <a href="/delete/{{ s.id }}/">Delete</a></td>
  </tr>
  {% endfor %}
</table>
"""

EDIT_PAGE = """
<h1>Edit Student</h1>
<form method="post">
  {% csrf_token %}
  Name: <input name="name" value="{{ student.name }}"><br><br>
  Register No: <input name="register_no" value="{{ student.register_no }}"><br><br>
  Department: <input name="department" value="{{ student.department }}"><br><br>
  <button type="submit">Update</button> <a href="/">Cancel</a>
</form>
"""


def show(request, html, data):
    page = engines['django'].from_string(html)
    return HttpResponse(page.render(data, request))


# ---------- CRUD FUNCTIONS ----------
def home(request):                      # READ
    return show(request, LIST_PAGE, {'students': Student.objects.all()})


def add(request):                       # CREATE
    if request.method == 'POST':
        Student.objects.create(name=request.POST['name'],
                               register_no=request.POST['register_no'],
                               department=request.POST['department'])
    return redirect('/')


def edit(request, id):                  # UPDATE
    student = Student.objects.get(id=id)
    if request.method == 'POST':
        student.name = request.POST['name']
        student.register_no = request.POST['register_no']
        student.department = request.POST['department']
        student.save()
        return redirect('/')
    return show(request, EDIT_PAGE, {'student': student})


def delete(request, id):                # DELETE
    Student.objects.get(id=id).delete()
    return redirect('/')


# ---------- URLS ----------
urlpatterns = [
    path('', home),
    path('add/', add),
    path('edit/<int:id>/', edit),
    path('delete/<int:id>/', delete),
]


# ---------- START THE SERVER ----------
if __name__ == '__main__':
    from django.core.management import execute_from_command_line
    execute_from_command_line([sys.argv[0], 'runserver'])
    ~~~

**Expected Result:**
<img width="323" height="158" alt="image" src="https://github.com/user-attachments/assets/f106d7d2-4387-4247-85ed-f6e6e066bff0" />
<img width="314" height="155" alt="image" src="https://github.com/user-attachments/assets/9a9f8ba2-69d0-4a8f-b8ba-ede8a12bd00a" />


A working Django MVT application that performs Create, Read, Update, and Delete operations on book records using Django ORM.
