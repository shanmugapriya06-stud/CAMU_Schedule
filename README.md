# Ex08 CAMU Schedule using Bootstrap
## Date: 27/11/26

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
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CAMU Schedule</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<nav class="navbar navbar-dark bg-primary">
  <div class="container-fluid">
    <a class="navbar-brand fw-bold" href="#">📚 CAMU Schedule</a>
    <span class="navbar-text text-white">Shanmugapriya</span>
  </div>
</nav>

<div class="container mt-4">
  <h2 class="text-center text-primary mb-1">Class Timetable</h2>
  <p class="text-center text-muted">Daily Class Schedule - Shanmugapriya</p>

  <div class="table-responsive shadow rounded">
    <table class="table table-bordered table-striped table-hover text-center align-middle mb-0 bg-white">
      <thead class="table-primary">
        <tr>
          <th>Day / Time</th>
          <th>9:00 - 10:00</th>
          <th>10:00 - 11:00</th>
          <th>11:15 - 12:15</th>
          <th>1:15 - 2:15</th>
          <th>2:15 - 3:15</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th>Monday</th>
          <td>Web Technology</td>
          <td>DBMS</td>
          <td>Maths</td>
          <td>Lab - WT</td>
          <td>Lab - WT</td>
        </tr>
        <tr>
          <th>Tuesday</th>
          <td>DBMS</td>
          <td>Web Technology</td>
          <td>English</td>
          <td>Maths</td>
          <td>Library</td>
        </tr>
        <tr>
          <th>Wednesday</th>
          <td>Maths</td>
          <td>DBMS Lab</td>
          <td>DBMS Lab</td>
          <td>Web Technology</td>
          <td>Sports</td>
        </tr>
        <tr>
          <th>Thursday</th>
          <td>English</td>
          <td>Maths</td>
          <td>Web Technology</td>
          <td>DBMS</td>
          <td>Seminar</td>
        </tr>
        <tr>
          <th>Friday</th>
          <td>Web Technology</td>
          <td>English</td>
          <td>DBMS</td>
          <td>Project</td>
          <td>Project</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="alert alert-info mt-4 text-center">
    <strong>Note:</strong> Lunch Break - 12:15 PM to 1:15 PM
  </div>
</div>

<footer class="bg-primary text-white text-center py-3 mt-4">
  <p class="mb-0">Designed by Shanmugapriya | CAMU Schedule | Ex - 08</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

## OUTPUT:
<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/30865848-3882-402b-a5e5-1035eb9c2909" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
