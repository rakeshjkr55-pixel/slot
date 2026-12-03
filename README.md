<img width="1917" height="1020" alt="Screenshot 2026-12-03 201306" src="https://github.com/user-attachments/assets/b4210728-54a5-4f9d-8e68-2fab8f650d45" /># Ex03 Time Table
## Date:

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
from django.shortcuts import render

def home(request):
    return render(request, 'home.html')
    from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('timetable.urls')),
]
{% load static %}
<!DOCTYPE html>
<html>
<head>
    <title>Semester Examination Timetable</title>
    <link rel="stylesheet" href="{% static 'timetable/style.css' %}">
</head>
<body>

<h1>Semester Examination Timetable</h1>
<h2>December 2026</h2>

<table>
    <tr>
        <th>S.No</th>
        <th>Subject</th>
        <th>Exam Date</th>
        <th>Time</th>
    </tr>

    <tr>
        <td>1</td>
        <td>Python Programming</td>
        <td>10-12-2026</td>
        <td>10 AM - 1 PM</td>
    </tr>

    <tr>
        <td>2</td>
        <td>Database Management</td>
        <td>12-12-2026</td>
        <td>10 AM - 1 PM</td>
    </tr>

    <tr>
        <td>3</td>
        <td>Web Technology</td>
        <td>15-12-2026</td>
        <td>10 AM - 1 PM</td>
    </tr>
</table>

<footer>
    <p>© 2026 Semester Examination Timetable</p>
</footer>

</body>
</html>
body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #dbeafe, #fce7f3, #ede9fe);
    text-align: center;
    padding: 30px;
}

h1 {
    background: linear-gradient(90deg, #7c3aed, #ec4899);
    color: white;
    padding: 25px;
    border-radius: 15px;
}

h2 {
    color: #7c3aed;
}

table {
    width: 85%;
    margin: 30px auto;
    border-collapse: collapse;
    background: white;
}

th {
    background: #7c3aed;
    color: white;
    padding: 18px;
}

td {
    padding: 16px;
    border: 1px solid #ddd;
}

tr:nth-child(even) {
    background: #f3e8ff;
}

tr:hover {
    background: #bfdbfe;
}

footer {
    color: #7c3aed;
    margin-top: 30px;
}
python manage.py runserver


## OUTPUT
<img width="1917" height="1020" alt="Screenshot 2026-12-03 201306" src="https://github.com/user-attachments/assets/d4dbf6bd-f9ac-46d5-9550-2220782fc6f5" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
