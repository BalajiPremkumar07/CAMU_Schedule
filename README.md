# Ex08 CAMU Schedule using Bootstrap
## Date: 5.12.2026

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
<html>
    <head>
        <title>timetable</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h2>Balaji 26007368</h2>
        <table class="table">
            <caption align="center">TIME TABLE 26007368</caption>
            <tr class="bg-warning">
                <th>Day/Time</th>
                <th>MON</th>
                <th>TUE</th>
                <th>WED</th>
                <th>THU</th>
                <th>FRI</th>
            </tr>
            <tr class="bg-primary">
                <th>8-10</th>
                <td>beee</td>
                <td>math</td>
                <td>edm</td>
                <td>ca</td>
                <td>fwad</td>

            </tr>
            <tr class="bg-danger">
                <th >10-12</th>
                <td>fwad</td>
                <td>math</td>
                <td>ca</td>
                <td>edm</td>
            </tr>
            <tr class="bg-warning">
                <th>12-1</th>
                <td colspan="5">LUNCH</td>
            </tr>
            <tr class="bg-success">
                <th>1-3</th>
                <td rowspan="2">FREE</td>
                <td>mat</td>
                <td>mat</td>

            </tr>
            <tr class="bg-info">
                <th>3-5</th>
                <td rowspan="2">FREE </td>
                <td>fwad</td>
                <td>fwad</td>
            </tr>

        </table>

    </body>
</html>

```

## OUTPUT:
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/802cabf4-5616-488f-b7fb-1f879df1ec41" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
