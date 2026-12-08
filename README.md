# Ex08 CAMU Schedule using Bootstrap
## Date: 08/12/2026
## REG NO: 26016351

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

## PROGRAM

### 1. config/settings.py

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'schedule',
]
```

### 2. schedule/views.py

```python
from django.shortcuts import render

def home(request):
    return render(request, 'schedule/index.html')
```

### 3. config/urls.py

```python
from django.contrib import admin
from django.urls import path
from schedule import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
]
```

### 4. schedule/templates/schedule/index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU Student Dashboard</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

<nav class="navbar navbar-dark bg-primary shadow">
    <div class="container">
        <span class="navbar-brand fw-bold">CAMU Schedule</span>
        <span class="text-white">Student Dashboard</span>
    </div>
</nav>

<div class="container my-4">

    <div class="card bg-primary text-white mb-4 shadow">
        <div class="card-body">
            <h3>Welcome, Prakash!</h3>
            <p>Computer Science and Engineering</p>
            <p id="today"></p>
        </div>
    </div>

    <h4 class="mb-3">My Subjects</h4>

    <div class="row g-3 mb-4">

        <div class="col-6 col-md">
            <div class="card text-center shadow-sm h-100">
                <div class="card-body">
                    <h6>English</h6>
                    <button class="btn btn-sm btn-outline-primary" onclick="showSubject('English')">View</button>
                </div>
            </div>
        </div>

        <div class="col-6 col-md">
            <div class="card text-center shadow-sm h-100">
                <div class="card-body">
                    <h6>Maths</h6>
                    <button class="btn btn-sm btn-outline-primary" onclick="showSubject('Mathematics')">View</button>
                </div>
            </div>
        </div>

        <div class="col-6 col-md">
            <div class="card text-center shadow-sm h-100">
                <div class="card-body">
                    <h6>Python</h6>
                    <button class="btn btn-sm btn-outline-primary" onclick="showSubject('Python Programming')">View</button>
                </div>
            </div>
        </div>

        <div class="col-6 col-md">
            <div class="card text-center shadow-sm h-100">
                <div class="card-body">
                    <h6>Web Development</h6>
                    <button class="btn btn-sm btn-outline-primary" onclick="showSubject('Web Development')">View</button>
                </div>
            </div>
        </div>

        <div class="col-6 col-md">
            <div class="card text-center shadow-sm h-100">
                <div class="card-body">
                    <h6>Computer Architecture</h6>
                    <button class="btn btn-sm btn-outline-primary" onclick="showSubject('Computer Architecture')">View</button>
                </div>
            </div>
        </div>

    </div>

    <div class="d-flex flex-wrap justify-content-between align-items-center mb-3 gap-2">
        <h4>Weekly Class Timetable</h4>

        <select class="form-select w-auto" id="dayFilter" onchange="filterDay()">
            <option value="all">All Days</option>
            <option value="Monday">Monday</option>
            <option value="Tuesday">Tuesday</option>
            <option value="Wednesday">Wednesday</option>
            <option value="Thursday">Thursday</option>
            <option value="Friday">Friday</option>
        </select>
    </div>

    <input type="text" id="searchBox" class="form-control mb-3"
           placeholder="Search for a subject..." onkeyup="searchSubject()">

    <div class="table-responsive">
        <table class="table table-bordered table-striped table-hover text-center align-middle">

            <thead class="table-primary">
                <tr>
                    <th>Day</th>
                    <th>9:00 - 10:00</th>
                    <th>10:00 - 11:00</th>
                    <th>11:00 - 12:00</th>
                    <th>12:00 - 1:00</th>
                    <th>2:00 - 3:00</th>
                </tr>
            </thead>

            <tbody id="scheduleBody">
                <tr>
                    <th>Monday</th>
                    <td>Python</td>
                    <td>Maths</td>
                    <td>English</td>
                    <td>Lunch</td>
                    <td>Web Development</td>
                </tr>

                <tr>
                    <th>Tuesday</th>
                    <td>Computer Architecture</td>
                    <td>Python</td>
                    <td>Maths</td>
                    <td>Lunch</td>
                    <td>English</td>
                </tr>

                <tr>
                    <th>Wednesday</th>
                    <td>Web Development</td>
                    <td>English</td>
                    <td>Python</td>
                    <td>Lunch</td>
                    <td>Computer Architecture</td>
                </tr>

                <tr>
                    <th>Thursday</th>
                    <td>Maths</td>
                    <td>Web Development</td>
                    <td>Computer Architecture</td>
                    <td>Lunch</td>
                    <td>Python</td>
                </tr>

                <tr>
                    <th>Friday</th>
                    <td>English</td>
                    <td>Computer Architecture</td>
                    <td>Maths</td>
                    <td>Lunch</td>
                    <td>Web Development</td>
                </tr>
            </tbody>
        </table>
    </div>
</div>

<div class="modal fade" id="subjectModal" tabindex="-1">
    <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content">
            <div class="modal-header bg-primary text-white">
                <h5 class="modal-title">Subject Details</h5>
                <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal"></button>
            </div>

            <div class="modal-body">
                <h5 id="subjectName"></h5>
                <p>Selected subject from your CAMU timetable.</p>
            </div>

            <div class="modal-footer">
                <button class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
            </div>
        </div>
    </div>
</div>

<footer class="bg-primary text-white text-center py-3">
    © 2026 CAMU Schedule | Designed by Prakash S.
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

<script>
document.getElementById("today").innerHTML =
    "Today: " + new Date().toDateString();

function showSubject(subject) {
    document.getElementById("subjectName").innerHTML = subject;

    var modal = new bootstrap.Modal(document.getElementById("subjectModal"));
    modal.show();
}

function filterDay() {
    let selectedDay = document.getElementById("dayFilter").value;
    let rows = document.querySelectorAll("#scheduleBody tr");

    rows.forEach(row => {
        row.style.display =
            selectedDay === "all" || row.cells[0].innerText === selectedDay
            ? "" : "none";
    });
}

function searchSubject() {
    let search = document.getElementById("searchBox").value.toLowerCase();
    let rows = document.querySelectorAll("#scheduleBody tr");

    rows.forEach(row => {
        row.style.display =
            row.innerText.toLowerCase().includes(search) ? "" : "none";
    });

    document.getElementById("dayFilter").value = "all";
}
</script>

</body>
</html>
```


## OUTPUT:
![alt text](<screenshots/Screenshot 2026-12-08 185148.png>)
![alt text](<screenshots/Screenshot 2026-12-08 185209.png>)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
