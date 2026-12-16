# Ex08 CAMU Schedule using Bootstrap
## Date:26.11.2026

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
  <title>CAMU Schedule - KATHIR T.</title>
  <link href="https://jsdelivr.net" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

  <!-- Navigation Bar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
      <span class="navbar-text text-white">
        KATHIR T. | Reg No: 26011621
      </span>
    </div>
  </nav>

  <!-- Main Content -->
  <main class="container my-4 flex-grow-1">
    <div class="card shadow-sm border-0 mb-4">
      <div class="card-header bg-white py-3 text-center">
        <h1 class="h4 fw-bold text-uppercase mb-1">Saveetha Engineering College</h1>
        <h2 class="h6 text-primary fw-semibold mb-0">CAMU Class Timetable &ndash; KATHIR T. (Reg No: 26011621)</h2>
      </div>

      <div class="card-body p-3 p-md-4">
        <!-- Timetable -->
        <div class="table-responsive mb-4">
          <table class="table table-bordered table-striped table-hover align-middle text-center mb-0">
            <thead class="table-warning">
              <tr>
                <th scope="col">Day / Time</th>
                <th scope="col">8:00 - 10:00</th>
                <th scope="col">10:00 - 12:00</th>
                <th scope="col">12:00 - 1:00</th>
                <th scope="col">1:00 - 3:00</th>
                <th scope="col">3:00 - 5:00</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <th scope="row" class="table-warning">MONDAY</th>
                <td class="table-info"><strong>19MA211</strong><br><small>Statistics and Numerical Methods</small></td>
                <td class="table-info"><strong>19EE404</strong><br><small>Digital Electronics</small></td>
                <td rowspan="6" class="bg-white fw-bold align-middle">L<br>U<br>N<br>C<br>H</td>
                <td class="table-info text-muted">FREE SLOT</td>
                <td class="table-info"><strong>19AI302</strong><br><small>Engineering Design and Modelling</small></td>
              </tr>
              <tr>
                <th scope="row" class="table-warning">TUESDAY</th>
                <td class="table-info text-muted">FREE SLOT</td>
                <td class="table-info"><strong>19AI301</strong><br><small>Python Programming</small></td>
                <td class="table-info"><strong>19AI414</strong><br><small>Fundamentals of Web Application Development</small></td>
                <td class="table-info text-muted">FREE SLOT</td>
              </tr>
              <tr>
                <th scope="row" class="table-warning">WEDNESDAY</th>
                <td class="table-info"><strong>19MA211</strong><br><small>Statistics and Numerical Methods</small></td>
                <td class="table-info text-muted">FREE SLOT</td>
                <td class="table-info"><strong>ECA-M-SCOFT</strong><br><small>Mentor Meet</small></td>
                <td class="table-info"><strong>19AI414</strong><br><small>Fundamentals of Web Application Development</small></td>
              </tr>
              <tr>
                <th scope="row" class="table-warning">THURSDAY</th>
                <td class="table-info"><strong>19EE404</strong><br><small>Digital Electronics</small></td>
                <td class="table-info"><strong>19AI301</strong><br><small>Python Programming</small></td>
                <td class="table-info"><strong>19AI414</strong><br><small>Fundamentals of Web Application Development</small></td>
                <td class="table-info"><strong>19EE305</strong><br><small>Basic Electrical, Electronics and Measurement Engineering</small></td>
              </tr>
              <tr>
                <th scope="row" class="table-warning">FRIDAY</th>
                <td class="table-info"><strong>19EY701</strong><br><small>Career Development Skills</small></td>
                <td class="table-info"><strong>19AI301</strong><br><small>Python Programming</small></td>
                <td class="table-info text-muted">FREE SLOT</td>
                <td class="table-info"><strong>19AI302</strong><br><small>Engineering Design and Modelling</small></td>
              </tr>
              <tr>
                <th scope="row" class="table-warning">SATURDAY</th>
                <td class="table-info text-muted">FREE SLOT</td>
                <td class="table-info text-muted">FREE SLOT</td>
                <td class="table-info text-muted">FREE SLOT</td>
                <td class="table-info text-muted">FREE SLOT</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Subject Code Legend Table -->
        <div class="table-responsive">
          <table class="table table-bordered table-striped table-hover align-middle text-center mb-0">
            <thead class="table-warning">
              <tr>
                <th scope="col">S. No.</th>
                <th scope="col">Subject Code</th>
                <th scope="col">Subject Name</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>1</td>
                <td class="fw-semibold">19AI414</td>
                <td>Fundamentals of Web Application Development</td>
              </tr>
              <tr>
                <td>2</td>
                <td class="fw-semibold">19AI301</td>
                <td>Python Programming</td>
              </tr>
              <tr>
                <td>3</td>
                <td class="fw-semibold">19MA211</td>
                <td>Statistics and Numerical Methods</td>
              </tr>
              <tr>
                <td>4</td>
                <td class="fw-semibold">19EE404</td>
                <td>Digital Electronics</td>
              </tr>
              <tr>
                <td>5</td>
                <td class="fw-semibold">19AI302</td>
                <td>Engineering Design and Modelling</td>
              </tr>
              <tr>
                <td>6</td>
                <td class="fw-semibold">19EE305</td>
                <td>Basic Electrical, Electronics and Measurement Engineering</td>
              </tr>
              <tr>
                <td>7</td>
                <td class="fw-semibold">19EY701</td>
                <td>Career Development Skills</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </main>

  <!-- Footer -->
  <footer class="bg-dark text-white text-center py-3 mt-auto">
    <div class="container">
      <small>&copy; 2026 CAMU Schedule | Designed by <strong>KATHIR T.</strong> (Reg No: 26011621)</small>
    </div>
  </footer>

  <script src="https://jsdelivr.net"></script>
</body>
</html>


## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
