# Ex08 CAMU Schedule using Bootstrap
## Date:
07/12/2026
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
index.html
```

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU Schedule - Gopikha</title>

    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- NAVIGATION BAR -->
    <nav class="navbar navbar-dark bg-dark">
        <div class="container-fluid">
            <span class="navbar-brand mb-0 h1">CAMU Schedule</span>
        </div>
    </nav>

    <div class="container-fluid px-3 px-md-4">

        <!-- COLLEGE LOGO -->
        <img src="saveetha_logo.png"
             class="img-fluid w-25 d-block mx-auto my-3"
             alt="Saveetha Engineering College Logo">

        <!-- HEADING -->
        <h3 class="text-center text-dark my-3">
            SLOT TIMETABLE - GOPIKHA SRI C
        </h3>

        <!-- MAIN TIMETABLE -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center align-middle">

                <thead class="table-secondary">
                    <tr>
                        <th>Day / Time</th>
                        <th>8.00 to 9.30 AM</th>
                        <th>9.45 to 11.15 AM</th>
                        <th>11.30 to 12.15 PM</th>
                        <th>12.15 to 1.00 PM</th>
                        <th>1.15 to 2.45 PM</th>
                        <th>3.00 to 4.30 PM</th>
                    </tr>
                </thead>

                <tbody>

                    <tr>
                        <th class="table-info">Monday</th>
                        <td>FWAD</td>
                        <td>Python</td>
                        <td rowspan="6" class="table-success fw-bold">LUNCH</td>
                        <td rowspan="6" class="table-warning fw-bold">MENTOR MEET</td>
                        <td>Free Slot</td>
                        <td>Free Slot</td>
                    </tr>

                    <tr>
                        <th class="table-info">Tuesday</th>
                        <td>Web</td>
                        <td>Calculus and Matrix Algebra</td>
                        <td>Calculus and Matrix Algebra</td>
                        <td>Free Slot</td>
                    </tr>

                    <tr>
                        <th class="table-info">Wednesday</th>
                        <td>Free Slot</td>
                        <td>Free Slot</td>
                        <td>Free Slot</td>
                        <td>EMPD</td>
                    </tr>

                    <tr>
                        <th class="table-info">Thursday</th>
                        <td>Python</td>
                        <td>Computer Architecture</td>
                        <td>EDM</td>
                        <td>EMPD</td>
                    </tr>

                    <tr>
                        <th class="table-info">Friday</th>
                        <td>Python</td>
                        <td>Free Slot</td>
                        <td>Free Slot</td>
                        <td>Free Slot</td>
                    </tr>

                    <tr>
                        <th class="table-info">Saturday</th>
                        <td>Computer Architecture</td>
                        <td>EDM</td>
                        <td>Web</td>
                        <td>Free Slot</td>
                    </tr>

                </tbody>

            </table>
        </div>

        <!-- SUBJECT DETAILS -->
        <h3 class="text-center text-dark my-4">
            SUBJECT DETAILS
        </h3>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover align-middle">

                <thead class="table-secondary text-center">
                    <tr>
                        <th>S.No</th>
                        <th>Subject Code</th>
                        <th>Subject Name</th>
                    </tr>
                </thead>

                <tbody>

                    <tr>
                        <td>1</td>
                        <td>19AI414</td>
                        <td>Fundamentals of Web Application Development (Web)</td>
                    </tr>

                    <tr>
                        <td>2</td>
                        <td>19AI301</td>
                        <td>Python</td>
                    </tr>

                    <tr>
                        <td>3</td>
                        <td>19MA201</td>
                        <td>Calculus and Matrix Algebra</td>
                    </tr>

                    <tr>
                        <td>4</td>
                        <td>19CS305</td>
                        <td>Computer Architecture (CA)</td>
                    </tr>

                    <tr>
                        <td>5</td>
                        <td>19AI302</td>
                        <td>Engineering Design and Modelling (EDM)</td>
                    </tr>

                    <tr>
                        <td>6</td>
                        <td>19AI303</td>
                        <td>Engineering Mechanics and Product Development (EMPD)</td>
                    </tr>

                </tbody>

            </table>
        </div>

    </div>

    <!-- FOOTER -->
    <footer class="bg-dark text-light text-center py-3 mt-4">
        Designed by GOPIKHA SRI C | B.E CSE
    </footer>

</body>
</html>
```

## OUTPUT:
<img width="1887" height="885" alt="Screenshot 2026-12-07 180944" src="https://github.com/user-attachments/assets/b52e327a-a504-42a7-97bd-212b85cf6360" />
<img width="1891" height="550" alt="Screenshot 2026-12-07 181000" src="https://github.com/user-attachments/assets/ca6a2515-d0b0-4b7f-9f26-eb288b17db80" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
