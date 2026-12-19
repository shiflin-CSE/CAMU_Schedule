# Ex08 CAMU Schedule using Bootstrap
## Date:19/12/2026
## reg no:26002292
## name: Shiflin dhishani s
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
'''
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Academic Timetable</title>

    <style>

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #F4F1F8;
            color: #333;
        }

        /* NAVIGATION */

        nav {
            background-color: #263746;
            padding: 20px 7%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        nav h2 {
            color: white;
            font-size: 23px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 25px;
            font-size: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: #F4A261;
        }

        /* MAIN CONTAINER */

        .container {
            width: 90%;
            margin: 25px auto;
        }

        /* BANNER */

        .banner {
            background: linear-gradient(
                120deg,
                #008B8B,
                #6A3D9A
            );

            padding: 55px 20px;
            text-align: center;
            color: white;
            border-radius: 18px;
        }

        .banner h1 {
            font-size: 36px;
            margin-bottom: 15px;
            letter-spacing: 2px;
        }

        .banner h3 {
            font-size: 21px;
            margin-bottom: 10px;
        }

        .banner p {
            font-size: 15px;
            line-height: 1.8;
        }

        .student-info {
            margin-top: 15px;
            background-color: rgba(255,255,255,0.15);
            padding: 12px;
            border-radius: 10px;
            display: inline-block;
            line-height: 1.8;
        }

        /* SECTION HEADINGS */

        .heading {
            text-align: center;
            margin: 30px 0 20px;
            color: #008B8B;
            font-size: 27px;
        }

        /* TABLE BOX */

        .table-box {
            background-color: white;
            padding: 18px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 650px;
            text-align: center;
        }

        th {
            background-color: #6A3D9A;
            color: white;
            padding: 16px 10px;
            font-size: 15px;
        }

        td {
            padding: 13px 8px;
            border: 1px solid #DADADA;
            font-size: 14px;
        }

        .day {
            background-color: #D8C8EA;
            font-weight: bold;
        }

        .subject {
            background-color: #D7F0EA;
        }

        .free {
            background-color: #F5E4D5;
            color: #555;
        }

        .lunch {
            background-color: #F4A261;
            color: white;
            font-weight: bold;
            writing-mode: vertical-rl;
            letter-spacing: 5px;
            font-size: 16px;
        }

        tr:hover td {
            filter: brightness(0.96);
        }

        /* SUBJECT DETAILS */

        .subject-table th {
            background-color: #008B8B;
        }

        .subject-table td {
            background-color: #E5F4F1;
            padding: 16px;
            text-align: left;
        }

        .subject-table td:first-child {
            text-align: center;
            font-weight: bold;
        }

        /* FOOTER */

        footer {
            margin-top: 40px;
            background-color: #263746;
            color: white;
            padding: 25px;
            text-align: center;
            line-height: 2;
        }

        footer span {
            color: #F4A261;
            font-weight: bold;
        }

        /* RESPONSIVE */

        @media(max-width: 650px) {

            nav {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 8px;
            }

            .banner h1 {
                font-size: 27px;
            }

            .container {
                width: 95%;
            }

        }

    </style>
</head>

<body>

    <!-- NAVIGATION -->

    <nav>

        <h2>My Academic Timetable</h2>

        <div>
            <a href="#home">Home</a>
            <a href="#timetable">Timetable</a>
            <a href="#subjects">Subjects</a>
        </div>

    </nav>


    <div class="container">

        <!-- HOME BANNER -->

        <section class="banner" id="home">

            <h1>MY SLOT TIME TABLE</h1>

            <h3>Academic Weekly Schedule</h3>

            <p>Plan Your Time, Build Your Future</p>

            <div class="student-info">

                <p>STUDENT NAME: R. KEERTHIKA</p>

                <p>REGISTER NUMBER: 26011835</p>

            </div>

        </section>


        <!-- WEEKLY TIMETABLE -->

        <h2 class="heading" id="timetable">
            Weekly Timetable
        </h2>

        <div class="table-box">

            <table>

                <tr>
                    <th>DAY</th>
                    <th>8-10</th>
                    <th>10-12</th>
                    <th>12-1</th>
                    <th>1-3</th>
                    <th>3-5</th>
                </tr>

                <tr>
                    <td class="day">MONDAY</td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">WEB APP</td>
                    <td class="lunch" rowspan="6">LUNCH</td>
                    <td class="subject">PYTHON</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <td class="day">TUESDAY</td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">STATISTICS</td>
                    <td class="subject">ENGLISH</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <td class="day">WEDNESDAY</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">MENTOR</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <td class="day">THURSDAY</td>
                    <td class="subject">MACHINE</td>
                    <td class="subject">STATISTICS</td>
                    <td class="subject">ENGLISH</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <td class="day">FRIDAY</td>
                    <td class="subject">MACHINE</td>
                    <td class="subject">PYTHON</td>
                    <td class="subject">C PROGRAM</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <td class="day">SATURDAY</td>
                    <td class="subject">STATISTICS</td>
                    <td class="subject">C PROGRAM</td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">WEB APP</td>
                </tr>

            </table>

        </div>


        <!-- SUBJECT DETAILS -->

        <h2 class="heading" id="subjects">
            Subject Information
        </h2>

        <div class="table-box">

            <table class="subject-table">

                <tr>
                    <th>S.NO</th>
                    <th>SUBJECT CODE</th>
                    <th>SUBJECT NAME</th>
                </tr>

                <tr>
                    <td>1</td>
                    <td>4S3-1</td>
                    <td>PYTHON PROGRAMMING</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>4V1-2</td>
                    <td>COMMUNICATION ENGLISH</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>4I3-1</td>
                    <td>INTRODUCTION TO MACHINE LEARNING</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>4W2-1</td>
                    <td>WEB APPLICATION</td>
                </tr>

                <tr>
                    <td>5</td>
                    <td>4C1-1</td>
                    <td>C PROGRAMMING</td>
                </tr>

                <tr>
                    <td>6</td>
                    <td>4S2-1</td>
                    <td>STATISTICS</td>
                </tr>

            </table>

        </div>

    </div>


    <!-- FOOTER -->

    <footer>

        <h3>MY ACADEMIC TIMETABLE</h3>

        <p>Designed by: <span>R. KEERTHIKA</span></p>

        <p>Register Number: <span>26011835</span></p>

        <p>© 2026 All Rights Reserved</p>

    </footer>

</body>

</html>
'''

## OUTPUT:

<img width="1356" height="727" alt="Screenshot 2026-12-19 151929" src="https://github.com/user-attachments/assets/412f58a2-b7d1-4005-a064-280b6f44a1c4" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
