# Ex04 Time Table
# Date: 02-11-2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<html>
    <head>
        <title>SLOT TIMETABLE J Sanjana Singh (26008903)</title>
        <style>
        body {
    background-color: #e581ac;
    font-family: Arial, sans-serif;
    text-align: center;
}

/* First timetable */
table:first-of-type {
    background-color: #d6eaff;
    color: #17365d;
    border-collapse: collapse;
    width: 90%;
    margin: 20px auto;
}

/* Second subject table */
table:last-of-type {
    background-color: #e5f5ed;
    color: #205c43;
    border-collapse: collapse;
    width: 90%;
    margin: 20px auto;
}

/* Table headings */
th {
    background-color: #285b8f;
    color: white;
    padding: 12px;
}

/* Table cells */
td {
    padding: 12px;
    border: 1px solid white;
}

/* Heading text */
h2 {
    color: #17365d;
}
        
        </style>
    </head>
      <body>
        <img src="c:\Users\acer\Downloads\WhatsApp Image 2026-12-03 at 9.10.54 AM.jpeg" style="width: 100%;max-width:600px;height:auto;align=middle">
        <h2>SLOT TIMETABLE- J Sanjana Singh (26008903)</h2>
        <table>
        <tr>
            <th>DAY/TIME</th>
            <th>8.00-9.30</th>
            <th>9.45-11.15</th>
            <th>11.15-1.15</th>
            <th>1.15-2.45</th>
            <th>3.00-4.30</th>
        </tr>
        <tr>
            <td>MONDAY</td>
            <td>FWAD</td>
            <td>MATHS</td>
            <td rowspan="6" align="center"> B <br>
                 R <br>
                 E <br>
                 A <br>
                 K
            </td>
            <td>FREE SLOT</td>
            <td>CA</td>

        </tr>
        <tr>
            <td>TUESDAY</td>
            <td>FWAD</td>
            <td>PYTHON</td>
            <td>Maths</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <td>WEDNESDAY</td>
            <td>DE</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>CA</td>
        </tr>
        <tr>
            <td>THURSDAY</td>
            <td>FREE SLOT</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>

        </tr>
        <tr>
            <td>FRIDAY</td>
            <td>CDS</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <td>SATURDAY</td>
            <td>CA</td>
            <td>PYTHON</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
        </tr>
        </table>
      </body>
    <head>
        <style>
            
        </style>
      <body>
         
        <table>
           <tr>
                <th>S.NO</th>
                <th>SUBJECT CODE</th>
                <th>SUBJECT NAME</th>
            </tr>
            <tr>
                <td>1.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr>
                <td>2.</td>
                <td>19MA201</td>
                <td>Calculas and Matrix Algebra(MATHS)</td>
            </tr>
            <tr>
                <td>3.</td>
                <td>19AI301</td>
                <td>Python Programming (PYTHON)</td>
            </tr>
            <tr>
                <td>4.</td>
                <td>19EY708</td>
                <td>Career Development Skills (CDS)</td>
            </tr>
            <tr>
                <td>5.</td>
                <td>19CS305</td>
                <td>Computer Architecture (CA)</td>
            </tr>
            <tr>
                <td>6.</td>
                <td>19EE404</td>
                <td>Digital Electronics (DE)</td>
            </tr>            
        </table>
      </body>
    </head>
</html>
```
# OUTPUT
![alt text](<Screenshot (25).png>)

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
