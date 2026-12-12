Ex 03 - CRUD Web Application Development Using Django

## AIM:

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## DESIGN STEPS:

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
</head>
<body>

<h1>Student Management System</h1>

<h2>Add Student</h2>

<form method="POST">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Add Student</button>
</form>

<hr>

<h2>Student Records</h2>

<table border="1" cellpadding="10">

<tr>
    <th>ID</th>
    <th>Name</th>
    <th>Email</th>
    <th>Age</th>
    <th>Course</th>
    <th>Actions</th>
</tr>

{% for student in students %}
<tr>
    <td>{{ student.id }}</td>
    <td>{{ student.name }}</td>
    <td>{{ student.email }}</td>
    <td>{{ student.age }}</td>
    <td>{{ student.course }}</td>

    <td>
        <a href="{% url 'edit' student.id %}">Edit</a>

        |

        <a href="{% url 'delete' student.id %}">Delete</a>
    </td>
</tr>
{% empty %}
<tr>
    <td colspan="6">No students registered.</td>
</tr>
{% endfor %}

</table>

</body>
</html>
```


## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (254)" src="https://github.com/user-attachments/assets/e510d959-aa42-4c4a-a7a2-42f9f699d17d" />


## RESULT:

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

