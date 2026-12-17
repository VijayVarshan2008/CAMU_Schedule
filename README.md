# Ex08 CAMU Schedule using Bootstrap
## Date: 10/12/2026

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
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>
    <!-- Bootstrap 5 CSS CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

    <!-- Navigation Bar / Header -->
    <header>
        <nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
            <div class="container">
                <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
                <span class="navbar-text text-white-50 d-none d-sm-inline">
                    Weekly Academic Timetable (Mon – Sat) &middot; &copy; 2026 M VIJAY VARSHAN
                </span>
            </div>
        </nav>
    </header>

    <!-- Main Content -->
    <main class="container my-4 flex-grow-1">
        <!-- Heading -->
        <div class="text-center mb-4">
            <h2 class="fw-bold text-dark">Student Class Timetable</h2>
            <p class="text-muted mb-0">Monday to Saturday Weekly Grid</p>
        </div>

        <!-- Responsive Table Container -->
        <div class="table-responsive shadow-sm rounded bg-white">
            <table class="table table-bordered table-striped table-hover align-middle mb-0">
                <thead class="table-dark text-center">
                    <tr>
                        <th scope="col">Time</th>
                        <th scope="col">Monday</th>
                        <th scope="col">Tuesday</th>
                        <th scope="col">Wednesday</th>
                        <th scope="col">Thursday</th>
                        <th scope="col">Friday</th>
                        <th scope="col">Saturday</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <th scope="row" class="text-nowrap bg-white fw-bold text-primary">08:00 AM - 09:29 AM</th>
                        <td class="fw-semibold">19AI301 – Python Programming</td>
                        <td class="fw-semibold">19AI301 – Python Programming</td>
                        <td class="fw-semibold">19AI414 – Fundamentals of Web Application Development</td>
                        <td class="fw-semibold">19EN105 – Public Speaking</td>
                        <td class="fw-semibold">19AI414 – Fundamentals of Web Application Development</td>
                        <td class="fw-semibold">19CS305 – Computer Architecture</td>
                    </tr>
                    <tr>
                        <th scope="row" class="text-nowrap bg-white fw-bold text-primary">09:45 AM - 11:14 AM</th>
                        <td class="fw-semibold">19AI303 – Engineering Mechanics and Product Development</td>
                        <td class="text-center text-muted">—</td>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">19CS305 – Computer Architecture</td>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">19EY708 – Career Development Skills</td>
                    </tr>
                    <tr>
                        <th scope="row" class="text-nowrap bg-white fw-bold text-primary">11:30 AM - 12:14 PM</th>
                        <td class="text-center text-muted">—</td>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                    </tr>
                    <tr>
                        <th scope="row" class="text-nowrap bg-white fw-bold text-primary">12:15 PM - 12:59 PM</th>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="text-center text-muted">—</td>
                        <td class="text-center text-muted">—</td>
                        <td class="text-center text-muted">—</td>
                        <td class="text-center text-muted">—</td>
                    </tr>
                    <tr>
                        <th scope="row" class="text-nowrap bg-white fw-bold text-primary">01:15 PM - 02:44 PM</th>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">19AI303 – Engineering Mechanics and Product Development</td>
                        <td class="fw-semibold">19AI301 – Python Programming</td>
                        <td class="fw-semibold">19MA201 – Calculus and Matrix Algebra</td>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">19EN105 – Public Speaking</td>
                    </tr>
                    <tr>
                        <th scope="row" class="text-nowrap bg-white fw-bold text-primary">03:00 PM - 04:29 PM</th>
                        <td class="fw-semibold">19AI414 – Fundamentals of Web Application Development</td>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">19MA201 – Calculus and Matrix Algebra</td>
                        <td class="text-center text-muted">—</td>
                        <td class="fw-semibold">19AI302 – Engineering Design and Modelling</td>
                        <td class="fw-semibold">19AI302 – Engineering Design and Modelling</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3 mt-auto">
        <div class="container">
            <p class="mb-1">Designed &amp; Developed by <strong>M VIJAY VARSHAN</strong> | CAMU Schedule</p>
            <p class="mb-0 small text-white-50">&copy; 2026 M VIJAY VARSHAN. All rights reserved.</p>
        </div>
    </footer>

    <!-- Bootstrap 5 JS Bundle CDN -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## OUTPUT:
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/c81d3ca6-0722-4706-b616-a85b86b6d2fe" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
