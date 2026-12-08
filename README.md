# Ex08 CAMU Schedule using Bootstrap
## Date:08/12/2026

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

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background: #f2f5fa;
            font-family: Arial, sans-serif;
        }

        .header {
            background: linear-gradient(135deg, #263c88, #5271d9);
            color: white;
            padding: 30px;
            text-align: center;
            border-radius: 12px;
        }

        .schedule-card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        th {
            background-color: #263c88 !important;
            color: white !important;
            text-align: center;
        }

        td {
            text-align: center;
            padding: 18px !important;
        }

        .subject {
            background: #e4ebff;
            color: #263c88;
            border-radius: 6px;
            padding: 8px;
            font-weight: bold;
        }

        .break {
            background: #fff0d6;
            color: #a66a00;
            font-weight: bold;
        }
    </style>
</head>

<body>

<div class="container my-5">

    <div class="header mb-4">
        <h1>CAMU Schedule</h1>
        <p class="mb-0">Student Academic Timetable</p>
    </div>

    <div class="schedule-card">

        <div class="row mb-4">
            <div class="col-md-6">
                <h5>Student: Harish Kumar</h5>
                <p>Department: Artificial Intelligence and Machine Learning</p>
            </div>

            <div class="col-md-6 text-md-end">
                <h5>Academic Year: 2026-2027</h5>
                <p>Semester: I</p>
            </div>
        </div>

        <div class="table-responsive">
            <table class="table table-bordered table-hover">
                <thead>
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>12:00 - 1:00</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td><div class="subject">Python</div></td>
                        <td>Statistics</td>
                        <td>Digital Electronics</td>
                        <td class="break">Lunch</td>
                        <td>Web Development</td>
                        <td>Computer Architecture</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Statistics</td>
                        <td><div class="subject">Python</div></td>
                        <td>Engineering Design</td>
                        <td class="break">Lunch</td>
                        <td>Web Development</td>
                        <td>Digital Electronics</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>Computer Architecture</td>
                        <td>Python</td>
                        <td>Statistics</td>
                        <td class="break">Lunch</td>
                        <td>Digital Electronics</td>
                        <td>Career Skills</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Web Development</td>
                        <td>Engineering Design</td>
                        <td>Python</td>
                        <td class="break">Lunch</td>
                        <td>Statistics</td>
                        <td>Computer Architecture</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>Digital Electronics</td>
                        <td>Career Skills</td>
                        <td>Python</td>
                        <td class="break">Lunch</td>
                        <td>Engineering Design</td>
                        <td>Web Development</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div class="text-center mt-4">
            <p class="text-muted">© 2026 CAMU Student Schedule</p>
        </div>

    </div>
</div>

</body>
</html>





## OUTPUT:
<img width="1781" height="911" alt="image" src="https://github.com/user-attachments/assets/fc44ccf3-2b24-4782-95da-4a1d96c3154d" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
