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

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
            <span class="navbar-text text-white-50 d-none d-sm-inline">
                Weekly Academic Timetable (Mon – Sat)
            </span>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="container my-4 flex-grow-1">
        <!-- Heading -->
        <div class="text-center mb-4">
            <h2 class="fw-bold text-dark">Student Class Timetable</h2>
            <p class="text-muted mb-0">Structured Daily Schedule from Monday to Saturday</p>
        </div>

        <!-- Responsive Table Container -->
        <div class="table-responsive shadow-sm rounded bg-white">
            <table class="table table-bordered table-striped table-hover align-middle mb-0">
                <thead class="table-dark text-center">
                    <tr>
                        <th scope="col">Day</th>
                        <th scope="col">Time</th>
                        <th scope="col">Course Code &amp; Name</th>
                        <th scope="col">Slot</th>
                        <th scope="col">Venue</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- MONDAY -->
                    <tr>
                        <th scope="row" rowspan="4" class="text-center bg-white fw-bold text-primary">Monday</th>
                        <td class="text-nowrap">08:00 AM - 09:29 AM</td>
                        <td class="fw-semibold">19AI301 – Python Programming</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ156</span></td>
                        <td class="text-center fw-bold">2412</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">09:45 AM - 11:14 AM</td>
                        <td class="fw-semibold">19AI303 – Engineering Mechanics and Product Development</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ223</span></td>
                        <td class="text-center fw-bold">5481</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">12:15 PM - 12:59 PM</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="text-center"><span class="badge bg-info text-dark">26OD2M066</span></td>
                        <td class="text-center fw-bold">2653</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">03:00 PM - 04:29 PM</td>
                        <td class="fw-semibold">19AI414 – Fundamentals of Web Application Development</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ155</span></td>
                        <td class="text-center fw-bold">2511</td>
                    </tr>

                    <!-- TUESDAY -->
                    <tr>
                        <th scope="row" rowspan="3" class="text-center bg-white fw-bold text-primary">Tuesday</th>
                        <td class="text-nowrap">08:00 AM - 09:29 AM</td>
                        <td class="fw-semibold">19AI301 – Python Programming</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ156</span></td>
                        <td class="text-center fw-bold">2511</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">12:15 PM - 12:59 PM</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="text-center"><span class="badge bg-info text-dark">26OD2M066</span></td>
                        <td class="text-center fw-bold">2652</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">01:15 PM - 02:44 PM</td>
                        <td class="fw-semibold">19AI303 – Engineering Mechanics and Product Development</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ223</span></td>
                        <td class="text-center fw-bold">4512</td>
                    </tr>

                    <!-- WEDNESDAY -->
                    <tr>
                        <th scope="row" rowspan="4" class="text-center bg-white fw-bold text-primary">Wednesday</th>
                        <td class="text-nowrap">08:00 AM - 09:29 AM</td>
                        <td class="fw-semibold">19AI414 – Fundamentals of Web Application Development</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ155</span></td>
                        <td class="text-center fw-bold">4652</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">11:30 AM - 12:14 PM</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="text-center"><span class="badge bg-info text-dark">26OD2M066</span></td>
                        <td class="text-center fw-bold">2451</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">01:15 PM - 02:44 PM</td>
                        <td class="fw-semibold">19AI301 – Python Programming</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ156</span></td>
                        <td class="text-center fw-bold">2511</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">03:00 PM - 04:29 PM</td>
                        <td class="fw-semibold">19MA201 – Calculus and Matrix Algebra</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ024</span></td>
                        <td class="text-center fw-bold">4332</td>
                    </tr>

                    <!-- THURSDAY -->
                    <tr>
                        <th scope="row" rowspan="3" class="text-center bg-white fw-bold text-primary">Thursday</th>
                        <td class="text-nowrap">08:00 AM - 09:29 AM</td>
                        <td class="fw-semibold">19EN105 – Public Speaking</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ100</span></td>
                        <td class="text-center fw-bold">5371</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">09:45 AM - 11:14 AM</td>
                        <td class="fw-semibold">19CS305 – Computer Architecture</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ174</span></td>
                        <td class="text-center fw-bold">5651</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">01:15 PM - 02:44 PM</td>
                        <td class="fw-semibold">19MA201 – Calculus and Matrix Algebra</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ024</span></td>
                        <td class="text-center fw-bold">4332</td>
                    </tr>

                    <!-- FRIDAY -->
                    <tr>
                        <th scope="row" rowspan="3" class="text-center bg-white fw-bold text-primary">Friday</th>
                        <td class="text-nowrap">08:00 AM - 09:29 AM</td>
                        <td class="fw-semibold">19AI414 – Fundamentals of Web Application Development</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ155</span></td>
                        <td class="text-center fw-bold">4652</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">11:30 AM - 12:14 PM</td>
                        <td class="fw-semibold">ECA-SCOFT-M – SCOFT Mentor Meet</td>
                        <td class="text-center"><span class="badge bg-info text-dark">26OD2M066</span></td>
                        <td class="text-center fw-bold">4372</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">03:00 PM - 04:29 PM</td>
                        <td class="fw-semibold">19AI302 – Engineering Design and Modelling</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ032</span></td>
                        <td class="text-center fw-bold">4481</td>
                    </tr>

                    <!-- SATURDAY -->
                    <tr>
                        <th scope="row" rowspan="5" class="text-center bg-white fw-bold text-primary">Saturday</th>
                        <td class="text-nowrap">08:00 AM - 09:29 AM</td>
                        <td class="fw-semibold">19CS305 – Computer Architecture</td>
                        <td class="text-center"><span class="badge bg-secondary">26ODJ174</span></td>
                        <td class="text-center fw-bold">5651</td>
                    </tr>
                    <tr>
                        <td class="text-nowrap">09:45 AM - 11:14 AM</td>
                        <td class="fw-semibold">19EY708 – Career Development Skills</td>
                        <td
```

## OUTPUT:
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/5a6a01d6-63d5-4653-b897-1e87e9fa124b" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
